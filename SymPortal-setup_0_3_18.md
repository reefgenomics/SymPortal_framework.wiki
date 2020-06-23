To set up a local instance of the SymPortal analytical framework follow the directions below.
SymPortal is designed to run in a MacOS or Linux environment.

#### 1. Obtain a copy of the code

Dowload the
[latest release](https://github.com/SymPortal/SymPortal_framework/releases/latest) 
or [clone the repository](https://help.github.com/articles/cloning-a-repository/).


#### 2a. Configure settings.py

You will find a file in your chosen directory named: **settings_blank.py**.

Rename this file to **settings.py**.

Generate a bespoke secret key on the command line using:

`$ base64 /dev/urandom | head -c50`

or by visiting this site [here](https://www.miniwebtool.com/django-secret-key-generator/).

Paste it into your settings.py file so that:

`SECRET_KEY = ''`

becomes (key only for example)

`SECRET_KEY = '^3#q(9(ky$5#=tg$8m45k*5gh!==n&nh)5*8=hf0g)giob^mzd'`

Save the modified **settings.py**.

#### 2b. Configure sp_config.py

Rename the **sp_config_blank.py** file to **sp_config.py**.

Replace the value for the `user_name` and `user_email` variables in the **sp_config_blank.py** file.

e.g. 

`user_name = "undefined"` --> `user_name = "bcchume"`

`user_email = "undefined"` --> `user_email = "bcchume@symportal.org"`

You will not be contacted on this email, it will only be used to log your details with the DataSet and DataAnalysis objects. It will also be appended to output results.


#### 3. Create a conda environment
The requirements for SymPortal can all be satisfied using [Conda](https://conda.io).

Create the conda environment using the symportal_env.yml

Your conda base will need to be up to date (`$ conda update -n base conda`).

```console
$ conda env create -f symportal_env.yml
```

#### 4. Creating the database

SymPortal stores its results in a SQL database. 
This database can be either a [SQLite](https://www.sqlite.org) or [PostgreSQL](https://www.postgresql.org) database.

By default, SymPortal is configured to create a SQLite database. 
This is the simplest configuration. 
For fastest run times across large numbers of processors, users should consider upgrading to a PostgreSQL configuration.

To create the SQLite database and automatically populate it with the tables defined 
in the **dbApp/models.py** file we will use the `migrate` command from 
the [Django API](https://www.djangoproject.com/) via the **manage.py** entry point.
The migration files used to create the tables in your SQLite database have already been 
created and located [here](https://github.com/didillysquat/SymPortal_framework/tree/master/dbApp/migrations).'

Activate your Python environment and change into the **SymPortal_framework** directory. Then run:
```shell
$ python3 manage.py migrate
```

This command will create the **db.sqlite3** file in your working directory. 
This is your SQLite database populated with empty tables.


#### 5. Populating the local database with SymPortal's reference_sequences

An important aspect of the SymPortal framework is its enforced standardisation of data. 
The framework's quality controls ensure that all loaded sequence data goes from raw input 
to output following the same set of standards. 

One key part of this standardisation is the naming of sequences. 
The same nucleotide sequence should always have the same name and these nucleotide 
sequences should always represent the same region of the rDNA.

To ensure that SymPortal maintains good agreement with the important sequence names already existing in the 
literature, e.g. A1, D1, D4, D6, C1, C3, C15 and C21 to name just a few, 
the SymPortal database has been initialised using a carefully curated 
collection of > 350 commonly found sequences. 
However, ITS2 sequence diversity is immense and many thousands of sequences 
have already been loaded to SymPortal.org. To assign identities to these sequences SymPortal generates 
systematic alphanumeric identifiers, e.g. C3ac or D1cd. However, given the immensity of ITS2 
sequence diversity, not all sequences are given names. Only those sequences defined as DIVs and used 
to define ITS2 type profiles are named. I.e. only sequences used to characterise 
putative Symbiodiniaceae taxa are named.

A SymPortal analysis run locally is not integrated with the central SymPortal.org database. 
Whilst the local analysis could also generate alphanumeric identifiers, doing so would 
risk assigning alphanumeric identifiers that were inconsistent with the SymPortal.org database. 
I.e. more than one name could be associated to a single sequence or vice versa. To prevent an 
inconsistent mapping from arising, local runs of SymPortal do not generate alphanumeric identifiers 
for sequences that are currently unnamed. For DIVs output from local analyses, an alphanumeric identifier 
will be used if available; otherwise the UID from the local database will be used instead.

However, to aid in the identification of ITS2 type profiles and ITS2 sequences output from local analyses,
 a file containing a recent copy of all named sequences from the current SymPortal.org database is 
 provided in [refSeqDB.fa](https://github.com/SymPortal/SymPortal_framework/tree/master/symbiodiniumDB).

#### 5.1. Populating reference_sequences

To make use of the sequences contained in the 
[refSeqDB.fa](https://github.com/SymPortal/SymPortal_framework/tree/master/symbiodiniumDB) file, 
they must be input to the local database. A standalone script has been provided to do 
this: [populate_db_ref_seqs.py](https://github.com/SymPortal/SymPortal_framework/tree/master/populate_db_ref_seqs.py).

Simply run:
```shell
$ python3 populate_db_ref_seqs.py
```


#### 6. Checking your installation

If you have set up SymPortal correctly, you should be able to run the test.py module successfully.
Ensure that you are within the SymPortal_framework root directory and you 
have your virtual environment activated.
```console
$ python3 -m tests.tests
```
This will perform a data loading and a data analysis followed by a cleanup.

The end of the output should look similar to:
```console
Plotting between its2 type profile distances
Distance plots output to:
/Users/humebc/Documents/testing_2/SymPortal_framework/outputs/analyses/1/between_its2_type_profile_distances/C/2019-01-29_06-38-26.198583_between_its2_type_prof_dist_clade_C.svg
/Users/humebc/Documents/testing_2/SymPortal_framework/outputs/analyses/1/between_its2_type_profile_distances/C/2019-01-29_06-38-26.198583_between_its2_type_prof_dist_clade_C.png
data_analysis ID is: 1
Analysis testing SUCCESSFUL
Deleting /Users/humebc/Documents/testing_2/SymPortal_framework/outputs/analyses/1
Output directory deleted
test data_analysis 1 deleted
testing complete
```

#### A.1. Running the django_tests in the pycharm debugger (if you don't know what this is, ignore it)
To be able to run the django_tests within the pycharm IDE you must use the manage.py
manager.

Open 'Edit Configurations'.

Create a new configuration and give it an appropriate name.

Set 'Script path' to manage.py.

Set 'Parameters' to 'test tests.django_tests'

Set cwd to '\[path_to_repo\]/SymPortal_framework'

You should then be able to start it debugging from within the Pycharm IDE using the usual
debug button.