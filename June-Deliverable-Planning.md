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
### user policy limit design [due date June 5]

- come up with a design around defining a set of limits enforced on user submitted jobs. maybe an RFC is needed to formally define the limits and how job priorities are calculated?

---

## post-June 30 feature list

### dynamic limits: fairshare, age, QOS?

- implementation of a possible change in job priority after submission. would require access to job history DB to look at past usage and knowledge of how long a job is sitting in a queue to determine its age. 

---

##  additional features that would be very useful to have by day 1

- script to push existing Slurm associations to Flux association table so we don't have to re-add everyone to Flux's accounting database