### some documentation about the code in `write_jobs.py`

`get_jobs.py` uses an RPC to get Flux jobs that have transitioned to **INACTIVE**, parses the return object (a list of job dictionary objects), and writes the job records to a SQLite database.

`create_db.py` contains the following code snippet:

```python
# create table in DB
print("Creating inactive table in DB...")
conn.execute(
	"""
	CREATE TABLE IF NOT EXISTS inactive (
	    t_submit   text NOT NULL,
            name       text NOT NULL,
            t_run      text NOT NULL,
            t_cleanup  text NOT NULL,
            userid     text NOT NULL,
            ntasks     text NOT NULL,
            t_inactive text NOT NULL,
            t_depend   text NOT NULL,
            priority   text NOT NULL,
            state      text NOT NULL,
            t_sched    text NOT NULL,
            id         text PRIMARY KEY
	);"""
)
print("Created table successfully\n")
```

This code creates a new **inactive** table to store jobs that have transitioned to an **INACTIVE** state. Eventually, we will want to break up this one table into a multi-table database (see below for an example configuration). 

We can get the last job that transitioned to `INACTIVE` by using the following sorted query:

`SELECT id, t_submit FROM inactive ORDER BY t_inactive DESC LIMIT 1`

This query sorts the table by the last `t_inactive` time and returns just the job id and inactive time of that job. We can then extract the values from that query and write it to a temporary file so we know where we left off when we run **write_jobs.py** again.

The `attrs` list generates a pretty large RPC return, which could slow down performance. A closer look at Slurm's DB and what information they are grabbing could probably improve performance. The other factor is this program currently writes all job data to one table. To improve this we could emulate the structure of Slurm's database, which, from talking with Ryan Day, is structured like the following:

**[cluster name] (assoc | wckey)**
- this is a table with a unique ID for each user/bank or user/wckey combination
- contains limits (maxjobs, maxnodes, etc.), share, priority info, and QoS available

**[cluster name] (job | step)**
- one entry for every job or job step

The following:

```python
rpc_handle = flux.job.job_list(h, 0, attrs)

jobs = flux.job.job_list_get(rpc_handle)
```

returns a list of job dictionaries which are parsed and written to a DB in `write_to_db()`.

An idea for `write_jobs.py` could be to run as a cron job every _x_ minutes to grab the latest jobs after a certain timestamp _t_ and write them to a DB:

```python
from crontab import CronTab

my_cron = CronTab(user='moussa1')
job = my_cron.new(command='./write_jobs.py')
job.minute.every(5)

my_cron.write()
```

---
### simple demo

Within a Flux instance (`srun --pty --mpi=none -N3 flux start -o,-S,log-filename=out`), jobs are submitted and run:

```
bash-4.2$ flux mini submit --nodes=1 --ntasks=1 --cores-per-task=2 ./io-forwarding.py 120
4325954813952
bash-4.2$ flux mini submit --nodes=1 --ntasks=1 --cores-per-task=2 ./compute.py 120
4618046144512
```

After the jobs transition to **INACTIVE**, the RPC retrieves the newly-added job information and they get added to the **inactive** table:

```
            t_submit               name             t_run         t_cleanup userid ntasks        t_inactive          t_depend priority state           t_sched              id
29  1581532415.23556         compute.py  1581532415.25519  1581532535.94397  58985      1  1581532535.95446  1581532415.23556       16    32  1581532415.25071   4618046144512
30  1581532397.82576   io-forwarding.py  1581532397.84524  1581532518.77561  58985      1  1581532518.78605  1581532397.82576       16    32  1581532397.84077   4325954813952
```

And the last job to transition to **INACTIVE** gets saved in a temporary file:

```
showing contents of tmp file...
4618046144512
```