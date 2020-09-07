This page describes how to access the data stored in your SymPortal database.

It applies to versions V0.3.18 and V0.3.19.

# Contents

* [**The Django interface**](#the-django-interface)
    * [Starting a Python interactive shell and using the Django API to interact with your database](#starting-a-python-interactive-shell-and-using-the-django-api-to-interact-with-your-database)
    * [Importing database objects](#importing-database-objects)
* [**Interacting with your database**](#interacting-with-your-database)
    


# The Django interface
SymPortal uses an [API provided as part of the Django module](https://docs.djangoproject.com/en/3.1/intro/tutorial02/#playing-with-the-api) to interact with the SymPortal database. By using the Django API, the database can be queried in an interactive Python shell using Python objects, rather than having to write SQL.

### Starting a Python interactive shell and using the Django API to interact with your database
To start a Python shell and connect to your database using Django, 
run the following command from within your SymPortal_framework base directory:
```console
(symportal_env) $ python3 manage.py shell

Python 3.8.2 | packaged by conda-forge | (default, Apr 24 2020, 08:20:52) 
Type 'copyright', 'credits' or 'license' for more information
IPython 7.14.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```

### Importing database objects
To work with any database objects in this interactive shell you will first need to 
import them from the models.py file that is in your SymPortal_framework/dbApp/ directory. 
The following command will import all database objects:
```console
In [1]: from dbApp.models import *
```

# Interacting with your database
The [models.py](https://github.com/SymPortal/SymPortal_framework/blob/master/dbApp/models.py) file describes
 the different classes, their attributes, and relationships to other classes.

A thorough introduction to how to work with the Django API can be found in 
the [official docs](https://docs.djangoproject.com/en/3.1/intro/tutorial02/#playing-with-the-api).

