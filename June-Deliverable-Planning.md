### incorporate setup tools for flux-accounting repository

- pyproject.toml, setup.py: allows us to define the build system as a dependency, define meta-data and any install requirements 
- integrate repository with Flux install so that accounting database gets built and set up with Flux installation
- **end criteria**: flux-accounting gets built with Flux installation, database gets created

This could be done in parallel with the other tasks leading up to June since it is not entirely related to the functionality within flux-accounting.

### user/accounting database creation to store user data, limits (also known as **associations**) - due date May 1

- **end criteria**: be able to add/remove a user to the database, edit limits
- front end tool or command line args to add new users

### user policy limit design - due date May 8

- come up with a design around defining a set of limits enforced on user submitted jobs. maybe an rfc needed to formally define the limits and how job priorities are calculated?

### front end interface to getting job usage data, which would be used to create reports for job usage - due date May 29

- work is relevant to flux-framework/flux-core PR #2880  


#### additional features that would be very useful to have by day 1
- script to push existing Slurm associations to Flux association table so we don't have to re-add everyone to Flux's accounting database