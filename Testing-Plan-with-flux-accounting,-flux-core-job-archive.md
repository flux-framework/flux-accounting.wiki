[WIP]

This document plans to outline the testing plan for the first stage of flux-accounting and the job archive in flux-core. 

### flux-accounting

#### goals

##### test successful installation alongside flux-core

- are the instructions for installing flux-accounting clear and understandable?
- were there additional things needed to be done that should be documented regarding the installation?

##### flux-accounting commands

- is the help command descriptive of the functionality available in flux-accounting?
- does the process for creating a database file for Flux users make sense or need changes?
- are the subcommands for adding, removing, editing users intuitive?
- is it preferable to launch into a SQLite shell to interface with the database file? more preferable to use the subcommands? more preferable to write your own interface to tailor your own needs?
- do any of the subcommands need a rework? 

##### comparison between `sacctmgr` and `flux account`

