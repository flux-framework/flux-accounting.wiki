### July

##### get both outstanding PR's merged
- [#19](https://github.com/flux-framework/flux-accounting/pull/19) - add `make install` to repo to allow it to be installed alongside flux-core
- [#21](https://github.com/flux-framework/flux-accounting/pull/21) - add configurable database path for FluxAccounting.db for both creation of database and utilization of subcommands

##### set up testing environment for flux-accounting
- [testing description page](https://github.com/flux-framework/flux-accounting/wiki/Testing-Plan-with-flux-accounting,-flux-core-job-archive)
- single user instance? or interactive Docker image with flux-accounting?
- feedback from Ryan Day on flux-accounting, job archive

### August

##### integrate multi-factor job priority calculation into job submission
- continuation of discussions on GitHub issues ([#8](https://github.com/flux-framework/flux-accounting/issues/8), [#9](https://github.com/flux-framework/flux-accounting/issues/9))
- to start, the focus should be on static job priority factors = job size factor, queue factor. as the priority calculator matures we can start to add dynamic factors = age factor, fair-share factor 

### September

##### integrate flux-accounting's association table with job submission
- have some sort of check for account in table on job submission?

