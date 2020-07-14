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

| `sacctmgr`             | `flux account`                |
| ---------------------- | ----------------------------- |
| `sacctmgr add user`    | `flux account add-user`       |
| `sacctmgr delete user` | `flux account delete-user`    |
| `sacctmgr list user`   | `flux account view-user`      |
| `sacctmgr modify user` | `flux account edit-user`      |

### job-archive

##### accessibility of job archive

- do job records contain the necessary data? are there types of data missing?
- is it relatively straightforward to gather and parse job record data from the job archive?
- do you see yourself writing your own scripts to parse job data to build your reports or will a front-end interface to the job-archive be more useful?  

### testing environment details (job-archive)

##### option 1: launch into a single user instance and submit a bunch of jobs

##### option 2: launch into interactive Docker container

### Option 2 Setup Instructions and Examples

From your terminal, check your Docker version:

```
$ moussa1@trinity1 ~$ docker --version
Docker version 19.03.8, build afacb8b
```

Pull down the `fluxorama-with-accounting` image from [Docker Hub](https://hub.docker.com/r/moussa1/fluxorama-with-accounting):

```
moussa1@trinity1 ~$ docker pull moussa1/fluxorama-with-accounting
Using default tag: latest
latest: Pulling from moussa1/fluxorama-with-accounting
.
.
.
Digest: sha256:a5ea6d8b185521a5277f2efaacb811ef69dedd41c99f918a1a791a15a3d1eab8
Status: Downloaded newer image for moussa1/fluxorama-with-accounting:latest
docker.io/moussa1/fluxorama-with-accounting:latest
```

Run the Docker container with the following command:

```
moussa1@trinity1 ~$ docker run -ti --privileged=true -v /sys/fs/cgroup:/sys/fs/cgroup:ro -p 8080:7681 moussa1/fluxorama-with-accounting
```

Then, from your web browser, go to **localhost:8080**. This will bring up an interactive terminal in your browser from which you can run `flux` commands:

```
Welcome to Flux-o-rama! A Flux system instance test environment and playground.
[fluxuser@1880c353bc24 ~]$ flux --version
commands:               0.17.0
libflux-core:           0.17.0
libflux-security:       0.4.0
build-options:          +caliper+hwloc==1.11.6
```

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

and the database (**FluxAccounting.db**) is located at `/usr/flux-db/`:

```
/usr/flux-db/
└── FluxAccounting.db
```

The user `fluxuser` has permissions to write/edit values in the database. you can run any of the `flux account` commands; just remember to either specify the path to the database when running any of the commands, or be in the same directory as the database:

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