* `create_db()` creates two new tables:

**job_usage_factor_table**: stores past job usage factors per user in the association table

When a user is added to **association_table**, they are also added to to **job_usage_factor_table**. 

The amount of columns in **job_usage_factor_table** are determined by two parameters: **PriorityUsageResetPeriod** and **PriorityDecayHalfLife**, each which represent a number of weeks by which to hold usage factors up to the time period where jobs no longer play a factor in calculating a usage factor. If these options aren't specified, the table defaults to 4 usage columns, each which represent one week's worth of jobs. 

**cluster_job_usage_factor_table**: stores past job usage factors for all jobs that run in the cluster. This table has the same usage period columns as **job_usage_factor_table** and is included in the job usage calculation for a specific user.

`job_archive_interface.py` gets new functions:

```python
def calc_usage_factor(jobs_conn, acct_conn, user, bank, priority_decay_half_life=None, priority_usage_reset_period=None,)
```

The value of **priority_decay_half_life** determines how far back to go to retrieve jobs in the job-archive. The number of weeks is converted to seconds by multiplying it by 604800. It then uses `view_job_records` to filter out the job archive and retrieve a user's jobs that have completed in the time period specified. 

```python
view_job_records(jobs_conn, output_file, user=user, before_end_time=(time.time() - after_start_time))
``` 

I modeled the usage factor calculation after [Slurm's](https://slurm.schedmd.com/classic_fair_share.html) model, which looks at the ratio of a user's historical usage to the rest of the cluster's historical usage.

```python
def apply_decay_factor(decay_factor, acct_conn, user=None, bank=None):
```

The past usage factors have a the decay factor D (0.5) applied to them before they are added to the user's current usage factor. 

**usage_user_past** = `( D * Ulast_period) + (D * D * Uperiod-2) + ...`

After the current usage factor is calculated, it is written to **job_usage_factor_table** along with the other, older factors. The oldest factor gets removed from the table since it is no longer needed. 

The same process is repeated for the cluster's historical job usage factor.

The two usage factors are then divided to get a ratio: `usage_user_historical / usage_cluster_historical`

