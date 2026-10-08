# 🐍 Python Virtual Environments Guide

This guide covers creating, managing, and troubleshooting isolated Python virtual environments for data automation, ETL pipelines, and web scrapers.

## 🎨 Why Use Virtual Environments? 

Virtual environments create an isolated environment for Python projects. This ensures that project-specific packages (such as `pandas`, `Selenium`, or `BeautifulSoup`) don't conflict with system libraries or other project dependencies.


Installationn

```bash
$ pip install virtualenv
```

Create Environments Directory for all environments

```bash
$ mkdir Environments
```

Create virtual environment for project

```bash
$ virtualenv project1
```

Activate virtual environment
```bash
$ source project1/bin/activate
```

Deactivate virtual environment
```bash
$ deactivate
```

Delete virtual environment
```bash
$ deactivate
$ rm -rf project1
```

View python installation
```bash
$ which python
```

view packages
```bash
$ pip list
```

write package names and versions from virtual environment for export
```bash
pip freeze --local requirements.txt
```

Specify python version for environment
```bash
$ virtualenv -p /usr/bin/python2.7 project2_py27
```

Install packages from requirements.txt
```bash
$ pip install -r requirements.txt
```

