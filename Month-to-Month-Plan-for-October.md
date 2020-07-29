### July

##### get both outstanding PR's merged ✓
- [#19](https://github.com/flux-framework/flux-accounting/pull/19) - add `make install` to repo to allow it to be installed alongside flux-core 
- [#21](https://github.com/flux-framework/flux-accounting/pull/21) - add configurable database path for FluxAccounting.db for both creation of database and utilization of subcommands 

##### set up testing environment for flux-accounting ✓
- [testing description page](https://github.com/flux-framework/flux-accounting/wiki/Testing-Plan-with-flux-accounting,-flux-core-job-archive)
- single user instance? or interactive Docker image with flux-accounting?
- feedback from Ryan Day on flux-accounting, job archive

### August

##### [COMPARISON]: integrate fairshare plugin to job priority OR start multifactor priority plugin for job priority

###### fairshare route 

Enable fairshare to help calculate job priorities on submission. Requires reads of flux-accounting DB, flux-core's job-archive DB, and flux-sched. Will later be integrated as a factor in a multi-factor job priority calculation. 

- relevant docs: [fairshare documentation](https://github.com/flux-framework/flux-accounting/wiki/fairshare-documentation), [fairshare documentation as it relates to flux accounting, flux core's job archive](https://github.com/flux-framework/flux-accounting/wiki/fairshare-documentation-as-it-relates-to-flux-accounting,-flux-core's-job-archive)
- relevant issues: [#7](https://github.com/flux-framework/flux-accounting/issues/7)

###### multifactor job priority

Start multifactor job priority plugin with job-manager that to start, will have static job priority factors (job size factor, queue factor)

- relevant issues: [flux-sched #638](https://github.com/flux-framework/flux-sched/issues/638#issuecomment-629563041), [#8](https://github.com/flux-framework/flux-accounting/issues/8), [#9](https://github.com/flux-framework/flux-accounting/issues/9)
- once this plugin's foundation has been set, we can start adding dynamic priority factors (fairshare factor, age factor) to further develop multifactor job priority

### September

##### integrate flux-accounting's association table with job submission
- have some sort of check for account in table on job submission?

