### incorporate setup tools for flux-accounting repository

- pyproject.toml, setup.py: allows us to define the build system as a dependency, define meta-data and any install requirements 
- integrate repository with Flux install so that accounting database gets built and set up with Flux installation

**end criteria**: flux-accounting gets built with Flux installation, database gets created. This could be done in parallel with the other tasks leading up to June since it is not entirely related to the functionality within flux-accounting.

### user/accounting database creation to store user account data, possibly limits (also known as **associations**) [due date May 8]

- need a table to store user information, like an ID, user name, administrative level, account to submit jobs under, etc. 

**end criteria**: be able to add/remove a user to, edit values in the association table with SQLite queries

### front-end tool/interface to user accounting database [due date May 22]

- SQLite queries are powerful, but they can be tedious to write. front-end tools would make adding users, editing fields in a table faster and more convenient

**end criteria**: be able to add/remove a user to, edit values in the association table with command line arguments

### Checklist (direct with flux-accounting repo)

- script to create a SQLite database with a table to store user information ✓
- front end tool to interact with SQLite database from directory where file is 
located instead of launching into a SQLite shell ✓
- definition of user policy limits in accounting database: max jobs, shares, max wall time 
per job ✓
- integration with Flux install so that it gets installed as a module with the
system instance

### Checklist (maybe not directly related to flux-accounting repo)

 - enforce user policy limits when users exceed the limits defined in the 
 association table (when a user submits a request for an allocation, perform a
 check on this table to see if they have already reached their max limits)
 - incorporate __static__ multi-factor priorities (job size and the queue they request)
 to generate an initial job priority
     - in Slurm, these limits are defined in a configuration file (/etc/slurm/slurm.conf)
     
- integrate __dynamic__ multi-factor priorities (age of submission, fair-share)
to further refine a job's priority
     - fair-share specifically would need to look at job history and past resource
     usage to calculate fair share values (so, I think this would need information 
     from the job-archive module)