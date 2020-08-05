### Interactive Docker Container Setup Instructions

From your terminal, check your Docker version:

```
$ moussa1@trinity1 ~$ docker --version
Docker version 19.03.8, build afacb8b
```

Pull down the `fluxorama-with-accounting` image from [Docker Hub](https://hub.docker.com/r/moussa1/fluxorama-with-accounting):

```
moussa1@trinity1 ~$ docker pull moussa1/fluxorama-with-accounting:latest
Using default tag: latest
latest: Pulling from moussa1/fluxorama-with-accounting
.
.
.
Digest: sha256:a5ea6d8b185521a5277f2efaacb811ef69dedd41c99f918a1a791a15a3d1eab8
Status: Downloaded newer image for moussa1/fluxorama-with-accounting:latest
docker.io/moussa1/fluxorama-with-accounting:latest
```

You can run the Docker container with the following command:

```
moussa1@trinity1 ~$ FLUXUSER_PASSWORD=foo docker run -e FLUXUSER_PASSWORD --tmpfs=/run -ti -v /sys/fs/cgroup:/sys/fs/cgroup:ro -p127.0.0.1:8000:7681 moussa1/fluxorama-with-accounting
```

Then, from your web browser, go to **localhost:8000**. This will bring up an interactive terminal in your browser from which you can run `flux` commands:

```
Welcome to Flux-o-rama! A Flux system instance test environment and playground.
[fluxuser@1880c353bc24 ~]$ flux --version
commands:               0.17.0
libflux-core:           0.17.0
libflux-security:       0.4.0
build-options:          +caliper+hwloc==1.11.6
```

---

You can submit jobs as **fluxuser**:

```
[fluxuser@1880c353bc24 ~]$ flux mini submit -n 3 hostname
2410550394880
[fluxuser@1880c353bc24 ~]$
```

Or as another user:

```
[fluxuser@1880c353bc24 ~]$ sudo su user2
[user2@1880c353bc24 fluxuser]$ flux mini submit -n 1 hostname
20547559751680
[user2@1880c353bc24 fluxuser]$
```

You can query and look at past jobs using Flux's **job-archive** module, which stores inactive jobs in a SQLite database. The DB is located at `/var/lib/flux/jobs.db`. You will need to `sudo` in order to read records from this database:

```
[fluxuser@1880c353bc24 ~]$ sudo sqlite3 /var/lib/flux/jobs.db
SQLite version 3.26.0 2018-12-01 12:34:55
Enter ".help" for usage hints.
sqlite>
```

Let's add some formatting to our queries to make output look nicer:

```
sqlite> .mode columns
sqlite> .headers on
```
Here are the columns of the `jobs` table in the job-archive DB:

```
sqlite> PRAGMA table_info(jobs);
cid         name        type        notnull     dflt_value  pk        
----------  ----------  ----------  ----------  ----------  ----------
0           id          CHAR(16)    0                       1         
1           userid      INT         0                       0         
2           ranks       TEXT        0                       0         
3           t_submit    REAL        0                       0         
4           t_sched     REAL        0                       0         
5           t_run       REAL        0                       0         
6           t_cleanup   REAL        0                       0         
7           t_inactive  REAL        0                       0         
8           eventlog    TEXT        0                       0         
9           jobspec     TEXT        0                       0         
10          R           TEXT        0                       0 
```

And we can write queries to get job info:

```
sqlite> SELECT userid,id,t_submit,t_run,t_inactive,R from jobs;
userid      id             t_submit          t_run           t_inactive        R                                                                            
----------  -------------  ----------------  --------------  ----------------  -----------------------------------------------------------------------------
2001        2410550394880  1594834322.78774  1594834322.808  1594834322.87507  {"version":1,"execution":{"R_lite":[{"rank":"0","children":{"core":"0-2"}}]}}
2202        2054755975168  1594835454.78189  1594835454.801  1594835454.86345  {"version":1,"execution":{"R_lite":[{"rank":"0","children":{"core":"0"}}]}} 
```

---

flux-accounting is installed to `/usr/lib64/flux-accounting/`:

```
.
├── accounting
│   ├── accounting_cli_functions.py
│   ├── accounting_cli.py
│   ├── create_db.py
│   ├── db_creation.log
│   ├── __init__.py
├── AUTHORS
├── CONTRIBUTING.md
├── COPYING
├── LICENSE -> COPYING
├── Makefile
├── NOTICE -> NOTICE.LLNS
├── NOTICE.LLNS
├── README.md
├── requirements.txt
├── setup.py
├── test
│   ├── FluxAccounting.db
│   ├── __init__.py
│   ├── test_accounting_cli.py
│   ├── test_create_db.py
│   └── test_example.py
└── tox.ini
```

and the database (**FluxAccounting.db**) is located at `/var/lib/flux-ba/`:

```
/var/lib/flux-ba/
└── FluxAccounting.db

0 directories, 1 file
```

The user **fluxuser** has permissions to write/edit values in the database. You can run any of the `flux account` commands; just remember to either specify the path to the database when running any of the commands, or be in the same directory as the database:

```
 [fluxuser@2baf5864c452 ~]$ flux account -h
usage: flux-account.py [-h] [-p PATH]
                       {view-user,add-user,delete-user,edit-user} ...

Description: Translate command line arguments into SQLite instructions for the
Flux Accounting Database.

positional arguments:
  {view-user,add-user,delete-user,edit-user}
                        sub-command help
    view-user           view a user's information in the accounting database
    add-user            add a user to the accounting database
    delete-user         remove a user from the accounting database
    edit-user           edit a user's value

optional arguments:
  -h, --help            show this help message and exit
  -p PATH, --path PATH  specify location of database file
```

To add a user:

```
$ [fluxuser@3ffa37028c90 ~]$ flux account -p /var/lib/flux-ba/FluxAccounting.db add-user --username=user1 --admin-level=1 --account=acct --parent-acct=pacct --shares=10 --max-jobs=100 --max-wall-pj=1440
```

To view a user's information:

```
 [fluxuser@77d24257b7a8 ~]$ flux account -p /var/lib/flux-ba/FluxAccounting.db view-user user1
   id_assoc  creation_time    mod_time  deleted user_name  admin_level account parent_acct  shares  max_jobs  max_wall_pj
0         1     1595363552  1595363552        0     user1            1    acct       pacct      10       100         1440
```

To edit a user's information:

```
 [fluxuser@77d24257b7a8 ~]$ flux account -p /var/lib/flux-ba/FluxAccounting.db edit-user --username=user1 --field=max_jobs --new-value=200
```

And to remove a user:

```
[fluxuser@77d24257b7a8 ~]$ flux account -p /var/lib/flux-ba/FluxAccounting.db delete-user user1
```

### Testing Guidelines/Questions

##### flux-accounting commands

- Is the help command (`flux account -h`) descriptive of the functionality available in flux-accounting?
- Are the subcommands for adding, removing, and editing user values intuitive and easy to use? 
- Is it preferable to launch into a SQLite shell to interface with the database file? Is it more preferable to use the subcommands? Or is it more preferable to write your own interface to tailor your own needs?
- Do any of the subcommands need a rework? 

##### comparison between `sacctmgr` and `flux account`

| `sacctmgr`             | `flux account`                |
| ---------------------- | ----------------------------- |
| `sacctmgr add user`    | `flux account add-user`       |
| `sacctmgr delete user` | `flux account delete-user`    |
| `sacctmgr list user`   | `flux account view-user`      |
| `sacctmgr modify user` | `flux account edit-user`      |

##### accessibility of job archive

- Do job records contain the necessary data for usage reports? Are there types of data missing?
- Is it relatively straightforward to gather and parse job record data from the job archive?
- Do you see yourself writing your own scripts to parse job data to build your reports, or will a front-end interface to query the job-archive be more useful?  