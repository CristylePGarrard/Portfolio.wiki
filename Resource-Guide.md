## Languages

### Python

##### Flask

If you wish to learn more about virtual environments here are a few helpful links. 
- Click [here](https://pypi.org/project/Flask/) to go to the Flask package documentation 


##### Virtual Environments

>Python applications will often use packages and modules that don’t come as part of the standard library. Applications will sometimes need a specific version of a library, because the application may require that a particular bug has been fixed or the application may be written using an obsolete version of the library’s interface.

>This means it may not be possible for one Python installation to meet the requirements of every application. If application A needs version 1.0 of a particular module but application B needs version 2.0, then the requirements are in conflict and installing either version 1.0 or 2.0 will leave one application unable to run.

>The solution for this problem is to create a virtual environment, a self-contained directory tree that contains a Python installation for a particular version of Python, plus a number of additional packages.

>Different applications can then use different virtual environments. To resolve the earlier example of conflicting requirements, application A can have its own virtual environment with version 1.0 installed while application B has another virtual environment with version 2.0. If application B requires a library be upgraded to version 3.0, this will not affect application A’s environment.
-- Introduction from documentation on python.org

If you wish to learn more about virtual environments here are a few helpful links. 

- Click [here](https://docs.python.org/3/tutorial/venv.html) to go to the python.org documentation about Virtual Environments
- Click [here](https://virtualenv.pypa.io/en/latest/) to go to the virtualenv package documentation 

I have notes about setting up and using the virtualenv library [here](https://github.com/CristylePGarrard/Portfolio/wiki/Virtual-Environments)

### Javasript

### Circuit Python

### SQL/NoSQL

## Platforms

### GitHub

##### Customizing Git Environment

`/etc/gitconfig` values applied to every user on the system and all their repos. _--system_ reads and writes from this file

`~/.gitconfig` or `~/.config/git/config` values applied personally to the user. _--global_ reads and writes to this file

`config` values applied to specific git directory that the file is in

`.git/config` will override `/etc/gitconfig` as each level overrides the values of the previous level

**Identity**

`% git config --global user.name "A. Wizard"`

`% git config --global user.email "a_wizard@wizardmail.com"`

**Editor**

git uses system default editor unless specified. I prefer to use vim

`% git config --global core.editor vim`

`% man git-config`

**Clone Repo**

`% git clone https://github.com/... <dir name>`



##### GitHub Pages

### Heroku
