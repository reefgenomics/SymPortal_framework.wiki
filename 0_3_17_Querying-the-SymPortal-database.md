This page describes how to access the data stored in your SymPortal database.

# Contents

* [**The Django interface**](#the-django-interface)
    * [Starting a Python interactive shell and using the Django API to interact with your database](#starting-a-python-interactive-shell-and-using-the-django-api-to-interact-with-your-database)
    * [Importing database objects](#importing-database-objects)
* [**Interacting with your database**](#interacting-with-your-database)
    * [Deleting and renaming objects](#deleting-and-renaming-objects)
* [**The database objects**](#the-database-objects)
    * [**Data loading-based objects**](#data-loading-based-objects)
        * [The _**DataSet**_ object](#the-DataSet-object)
        * [The _**DataSetSample**_ object](#the-DataSetSample-object)
        * [The _**CladeCollection**_ and _**DataSetSampleSequence**_ objects](#the-CladeCollection-and-DataSetSampleSequence-objects)
        * [The _**ReferenceSequence**_ object](#the-ReferenceSequence-object)
    * [**Data analysis-based objects**](#data-analysis-based-objects)
        * [The _**DataAnalysis**_ object](#the-data_analysis-object)
        * [The _**AnalysisType**_ object](#the-AnalysisType-object)
        * [The _**CladeCollectionType**_ object](#the-CladeCollectionType-object)

# The Django interface
SymPortal uses an [API provided as part of the Django module](https://docs.djangoproject.com/en/2.1/intro/tutorial02/#playing-with-the-api) to interact with the SymPortal database. By using the Django API, the database can be queried in an interactive Python shell using Python objects, rather than having to write SQL.

### Starting a Python interactive shell and using the Django API to interact with your database
To start a Python shell and connect to your database using Django, run the following command from within your SymPortal_framework base directory:
```console
(sp_venv) $ python3 manage.py shell

Python 3.6.5 |Anaconda, Inc.| (default, Apr 26 2018, 08:42:37) 
Type 'copyright', 'credits' or 'license' for more information
IPython 6.4.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```

### Importing database objects
To work with any database objects in this interactive shell you will first need to import them from the models.py file that is in your SymPortal_framework/dbApp/ directory. The following command will import all database objects:
```console
In [1]: from dbApp.models import DataSet, ReferenceSequence, DataSetSampleSequence, AnalysisType, AnalysisGroup, DataSetSample, DataAnalysis, CladeCollection, CladeCollectionType
```

# Interacting with your database
Eventually, an in depth description of the database schema will be provided as part of this wiki. For the time being, the [models.py](https://github.com/SymPortal/SymPortal_framework/blob/master/dbApp/models.py) file describes the different classes, their attributes, and relationships to other classes.

A thorough introduction to how to work with the Django API can be found in the [official docs](https://docs.djangoproject.com/en/2.1/intro/tutorial02/#playing-with-the-api), but for basic functions such as querying and deleting objects, the below code examples are a primer.

## Deleting and renaming objects
The below example uses the _**DataSet**_ class, however this code can be applied to any of the imported database classes.
```python
# import all the database model classes
In [1]: from dbApp.models import DataSet, ReferenceSequence, DataSetSampleSequence, AnalysisType, AnalysisGroup, DataSetSample, DataAnalysis, CladeCollection, CladeCollectionType

# display the id and name of each of the DataSet objects in your database
In [2]: for ds in DataSet.objects.all():
   ...:    print('{}:{}'.format(ds.id, ds.name))

1 first_DataSet_loading
2 second_DataSet_loading
3 third_DataSet_loading
4 fourth_DataSet_loading

# delete a DataSet object
In [2]:DataSet.objects.get(id=3).delete()
Out[3]: 
(43,
 {'dbApp.DataSetSampleSequence': 0,
  'dbApp.DataSet': 1,
  'dbApp.DataSetSample': 42})

In [3]: for ds in DataSet.objects.all():
   ...:    print('{}:{}'.format(ds.id, ds.name))

1 first_DataSet_loading
2 second_DataSet_loading
4 fourth_DataSet_loading

# delete several DataSet objects at once
In [4]:DataSet.objects.filter(id__in=[2,4]).delete()
Out[4]: 
(234,
 {'dbApp.CladeCollectionType': 0,
  'dbApp.DataSetSampleSequence': 196,
  'dbApp.DataSet': 2,
  'dbApp.DataSetSample': 16,
  'dbApp.CladeCollection': 20})

In [5]: for ds in DataSet.objects.all():
   ...:    print('{}:{}'.format(ds.id, ds.name))

1 first_DataSet_loading

# change the name of an object
In [6]: ds = DataSet.objects.get(id=1)

In [7]: ds.name = 'ADifferentName'

# remember to call the save method
In [8]: ds.save()

In [9]: ds
out[9]: <DataSet: ADifferentName>
```

# The database objects
## Data loading-based objects
The below example will give you an introduction into the structure of the database, the objects it holds, and their inter-relations through some code examples.

The data loading-based objects are:
* _**DataSet**_ - a collection of samples usually from the same study
* _**DataSetSample**_ - a single sample
* _**CladeCollection**_ - a collection of sequences of the same clade from a given sample
* _**DataSetSampleSequence**_ - an ITS2 sequence found in a single sample
* _**ReferenceSequence**_ - an ITS2 sequence that may be found in multiple samples

The following examples assume you have first run this `import` statement:

```python
# import all the database model classes
In [1]: from dbApp.models import DataSet, ReferenceSequence, DataSetSampleSequence, AnalysisType, DataSetSample, DataAnalysis, CladeCollection, CladeCollectionType
```
### The _**DataSet**_ object
```python
In [2]: for ds in DataSet.objects.all():
   ...:    print('{}:{}'.format(ds.id, ds.name))

1 first_DataSet_loading
2 second_DataSet_loading
3 third_DataSet_loading
4 fourth_DataSet_loading
```

_**DataSet**_ objects represent a set of samples that are usually part of a single study.
```python
# create a variable 'first_DataSet_var' and assign a DataSet object to it
In [2]: first_DataSet_var = DataSet.objects.get(id=1)

In [3]: first_DataSet_var
Out[3]: <DataSet: first_DataSet_loading>
```

All of the database objects have attributes. The full list can be seen in the [models.py](https://github.com/SymPortal/SymPortal_framework/blob/master/dbApp/models.py) file.
We'll take a look at a couple of useful ones here:
```python
In [4]: first_DataSet_var.name
Out[4]: 'first_DataSet_loading'

In [4]: first_DataSet_var.id
Out[4]: 1

In [5]: first_DataSet_var.reference_fasta_database_used
Out[5]: 'symClade.fa'

In [6]: first_DataSet_var.timeStamp
Out[6]: '2018-10-18 06:49:43.750268'
```
### The _**DataSetSample**_ object
All of the database objects are related to at least one other database object. Database objects can be queried according to these relationships. The _**DataSet**_ object has _**DataSetSample**_ objects associated with it.
```python
In [7]: dss_objects_var = DataSetSample.objects.filter(dataSubmissionFrom=first_DataSet_var)

In [8]: dss_objects_var
Out[8]: <QuerySet [<DataSetSample: AW0000216_BG8KK_12BA102>, <DataSetSample: AW0000128_BG8KK_12BA099>, <DataSetSample: AW0000136_BG8KK_12BA166>, <DataSetSample: AW0000120_BG8KK_12BA182>]>

In [9]: for dss_object in dss_objects_var:
   ...:    print('{}:{}'.format(dss_object.id, dss_object.name))

745 AW0000216_BG8KK_12BA102
746 AW0000128_BG8KK_12BA099
747 AW0000136_BG8KK_12BA166
748 AW0000120_BG8KK_12BA182

In [10]: dss_object = DataSetSample.objects.get(id=745)

In [11]: dss_object
Out[11]: <DataSetSample: AW0000216_BG8KK_12BA102>
```
#### __Some attributes of _**DataSetSample**_ objects:__

* _name_
* _initialTotSeqNum_ - the number of sequences after contig construction, before QC

* _post_seq_qc_absolute_num_seqs_ - absolute number of sequences after initial QC but before taxonomic QC (contains non-Symbiodiniaceae sequences)
* _initialUniqueSeqNum_ - the number of unique (distinct) sequences at same stage as above

* _finalTotSeqNum_ - absolute number of sequences after all QC including taxonomic QC (contains only Symbiodiniaceae sequences)
* _finalUniqueSeqNum_  - the number of unique (distinct) sequences at same stage as above

* _non_sym_absolute_num_seqs_ - absolute number of non-Symbiodiniaceae sequences
* _nonSymSeqsNum_ - the number of unique (distinct) sequences at the same stage as above

* _size_violation_absolute_ - absolute number of sequences thrown out due to size violations (too large or too small)
* _size_violation_unique_ - the number of unique (distinct) sequences at same stage as above

* _post_med_absolute_ - absolute number of sequences after all QC and Minimum Entropy Decomposition
* _post_med_unique_ - the number of unique (distinct) sequences at same stage as above

* _cladalSeqTotals_ - A comma separated list of the number of sequences from each of the Symbiodiniaceae clades

#### __meta-data attributes (these will be expanded in the future)__

* _sample_type_
* _host_phylum_
* _host_class_
* _host_order_
* _host_family_
* _host_genus_
* _host_species_
* _collection_latitude_
* _collection_longitude_
* _collection_date_
* _collection_depth_

### The _**CladeCollection**_ and _**DataSetSampleSequence**_ objects
_**DataSetSample**_ objects are associated with _**CladeCollection**_ objects. A _**CladeCollection**_ object holds all of the sequences (_**DataSetSampleSequence**_ objects) of a given clade from a given sample IF the total abundance of those sequences is greater than 200. If less than 200 then SymPortal deems this collection of sequences to be too small to attempt to predict ITS2 type profiles robustly (the probability of encountering sequencing depth artefacts is too high) and no _**CladeCollection**_ object will be created. To ensure that all sequences are still associated with every _**DataSetSample**_ (even if there are <200 sequences of a given clade), _**DataSetSampleSequence**_ objects are linked directly to each _**DataSetSample**_ object and to a _**CladeCollection**_.

```python
# get a QuerySet of the CladeCollection objects associated with the DataSetSample assigned to the dss variable
In [12]: cc_objects_var = CladeCollection.objects.filter(dataSetSampleFrom=dss_object)

In [13]: cc_objects_var
Out[13]: <QuerySet [<CladeCollection: AW0000216_BG8KK_12BA102>, <CladeCollection: AW0000216_BG8KK_12BA102>]>

# display the IDs of the CladeCollection objects associated with the DataSetSample object
In [14]: for cc in cc_objects_var:
    ...:     print(cc.id, cc.dataSetSampleFrom.name)
722 AW0000216_BG8KK_12BA102
723 AW0000216_BG8KK_12BA102

In [15]: cc_object_var = CladeCollection.objects.get(id=722)

In [16]: cc_object_var
Out[16]: <CladeCollection: AW0000216_BG8KK_12BA102>

# see what clade the CladeCollection object is
In [17]: cc_object_var.clade
Out[17]: 'D'

# get a QuerySet of the DataSetSampleSequence objects associated with the CladeCollection assigned to the cc_object_var variable
In [18]: dsss_objects_var = DataSetSampleSequence.objects.filter(cladeCollectionTwoFoundIn=cc_object_var)

In [19]: dsss_objects_var
Out[19]: <QuerySet [<DataSetSampleSequence: D1>, <DataSetSampleSequence: D4>, <DataSetSampleSequence: ID=17148>, <DataSetSampleSequence: D2>, <DataSetSampleSequence: ID=17150>, <DataSetSampleSequence: ID=17151>, <DataSetSampleSequence: ID=17152>, <DataSetSampleSequence: D1m>, <DataSetSampleSequence: ID=17154>, <DataSetSampleSequence: ID=17155>, <DataSetSampleSequence: D2.2>, <DataSetSampleSequence: ID=17157>, <DataSetSampleSequence: ID=17158>, <DataSetSampleSequence: ID=17159>, <DataSetSampleSequence: D17d>, <DataSetSampleSequence: D1r>, <DataSetSampleSequence: ID=17162>, <DataSetSampleSequence: D17e>, <DataSetSampleSequence: D17c>, <DataSetSampleSequence: ID=17165>]>

# remember that DataSetSampleSequence objects are also linked directly to the DataSetSample object:
In [20]: dss_object
Out[20]: <DataSetSample: AW0000216_BG8KK_12BA102>

In [21]: dsss_objects_directly_from_dss = DataSetSampleSequence.objects.filter(DataSetSample_from=dss_object)

In [22]: dsss_objects_directly_from_dss
Out[22]: <QuerySet [<DataSetSampleSequence: A3>, <DataSetSampleSequence: ID=17140>, <DataSetSampleSequence: ID=17141>, <DataSetSampleSequence: A1>, <DataSetSampleSequence: ID=17143>, <DataSetSampleSequence: ID=17144>, <DataSetSampleSequence: ID=17145>, <DataSetSampleSequence: D1>, <DataSetSampleSequence: D4>, <DataSetSampleSequence: ID=17148>, <DataSetSampleSequence: D2>, <DataSetSampleSequence: ID=17150>, <DataSetSampleSequence: ID=17151>, <DataSetSampleSequence: ID=17152>, <DataSetSampleSequence: D1m>, <DataSetSampleSequence: ID=17154>, <DataSetSampleSequence: ID=17155>, <DataSetSampleSequence: D2.2>, <DataSetSampleSequence: ID=17157>, <DataSetSampleSequence: ID=17158>, '...(remaining elements truncated)...']>

```
__Attributes of the _**DataSetSampleSequence**_ object__

The only attribute present on _**DataSetSampleSequence**_ objects, that isn't a relation to another database object, is _abundance_. This attribute holds the absolute abundance that this _**DataSetSampleSequence**_ was found at in the _**DataSetSample**_.

### The _**ReferenceSequence**_ object
Obviously it would be useful to know the name of the sequence (if it has one), its clade and its actual nucleic sequence (i.e. all those lovely AGCTs). Given that the same sequence may be found in multiple samples (think about the D1 or C3 sequence), this information (name, clade and sequence) is not stored with the **_DataSetSampleSequence_** object. Rather it is stored with the **_ReferenceSequence_** object. In this way, if two _**DataSetSample**_ objects both contain the C3 sequence, each sample can have a unique _**DataSetSampleSequence**_ object associated with it that will store the information on its abundance. But both of the **_DataSetSampleSequence_** objects will have the same _referenceSequenceOf_ attribute that will point to the 'C3' _**ReferenceSequence**_ object. In this way, the name, clade and sequence information for the C3 sequence need only be stored once, rather than storing it for every occurrence of the sequence. This offers a dramatic saving of space and speedup for the SymPortal implementation. Therefore, to get the name, clade and sequence of a given **_DataSetSampleSequence_**, we must examine the associated **_ReferenceSequence_** object.

```python
In [23]: for dsss in dsss_objects_directly_from_dss:
    ...:     print(dsss.id, dsss.referenceSequenceOf.name)
17139 A3
17140 4670
17141 4671
17142 A1
17146 D1
17147 D4
17148 4675

In [24]: dsss_var = DataSetSampleSequence.objects.get(id=17139)

In [25]: dsss_var
Out[25]: <DataSetSampleSequence: A3>

# will NOT work
In [26]: dsss_var.name
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-36-6a8b9711c4d6> in <module>()
----> 1 dsss_var.name

AttributeError: 'DataSetSampleSequence' object has no attribute 'name'

In [27]: dsss_var.sequence
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-37-08231c9b607d> in <module>()
----> 1 dsss_var.sequence

AttributeError: 'DataSetSampleSequence' object has no attribute 'sequence'

In [28]: dsss_var.clade
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-39-9a1828fd0519> in <module>()
----> 1 dsss.clade

AttributeError: 'DataSetSampleSequence' object has no attribute 'clade'


# now with accessing the ReferenceSequence object
In [29]: dsss_var.referenceSequenceOf
Out[29]: <ReferenceSequence: A3>

In [30]: ref_seq_of_dsss = dsss_var.referenceSequenceOf

In [31]: ref_seq_of_dsss.name
Out[31]: 'A3'

In [32]: ref_seq_of_dsss.clade
Out[32]: 'A'

In [33]: ref_seq_of_dsss.sequence
Out[33]: 'AATGGCCTCTTGAACGTGCATTGCGCTCTTGGGATATGCCTGAGAGCATGTCTGCTTCAGTGCTTCTACTTTCTTTTCTGCTGCTCTTGTTATCAGGAGCAGTGCTGCTGCATGCTTCTGCAATTGGCACTGGCATGCTAAGTACCAAGTTTCGCTTGCTGTTGTGACTGATCAACATCTCATGTCGTTTCAGTTGGCGAAACAAAGGCTTGTGTGTTCCAACACTTCCTA'
```
## Data analysis-based objects
The data analysis-based objects are:
* _**DataAnalysis**_ - An analysis that was run on a collection of **_DataSet_** objects
* _**AnalysisType**_ - An ITS2 type profile found in one or more _**CladeCollection**_
* _**CladeCollectionType**_ - An abstract object used to link the _**AnalysisType**_ and _**CladeCollection**_ objects. This object therefore represents the link between data loading-based and data analysis-based objects

Again, the examples in the following section assume you have first run this `import` statement:

```python
# import all the database model classes
In [1]: from dbApp.models import DataSet, ReferenceSequence, DataSetSampleSequence, AnalysisType, DataSetSample, DataAnalysis, CladeCollection, CladeCollectionType
```
### The _**DataAnalysis**_ object
The _**DataAnalysis**_ object represents an analysis that was run on a collection of _**DataSet**_ objects. It is run from the command line using the ```--analysis``` flag.

```python
In [2]: for da in DataAnalysis.objects.all():
    ...:     print(da.id, da.name)
1 first_analysis
2 second_analysis
3 third_analysis
4 fourth_analysis

In [3]: da_var = DataAnalysis.objects.get(id=13)

In [4]: da_var
Out[4]: <DataAnalysis: DataAnalysis object>
```
**Some useful attributes:**
* _name_
* _description_
* _listOfDataSubmissions_ - a comma-delimited list of the IDs of the _**DataSet**_ objects included in the analysis
* _timeStamp_

### The _**AnalysisType**_ object
The _**AnalysisType**_ object is the database's proxy for the ITS2 type profile. Each ITS2 type profile predicted/found in an analysis has a corresponding _**AnalysisType**_ object.

```python
In [5]: at_objects_var = AnalysisType.objects.filter(dataAnalysisFrom=da_var)

In [6]: at_objects_var
Out[6]: <QuerySet [<AnalysisType: C3-C3gulf-C3c-C3aq>, <AnalysisType: C3-C3gulf-C3d-C3i-C115c>]>

In [7]: for at in at_objects_var:
    ...:     print(at.id, at.name)
    ...:     
81 C3-C3gulf-C3c-C3aq
82 C3-C3gulf-C3d-C3i-C115c

In [8]: at_var = AnalysisType.objects.get(id=81)

In [9]: at_var
Out[9]: <AnalysisType: C3-C3gulf-C3c-C3aq>
```

**Some useful attributes:**
* _name_
* _dataAnalysisFrom_ - the _**DataAnalysis**_ object which the _**AnalysisType**_ is associated with
* _clade_ - the taxonomic clade
* _coDom_ - boolean; whether there is more than one sequence found as the most abundant sequence in this _**AnalysisType**_
* _orderedFootprintList_ - a comma separated list of the IDs of the _**ReferenceSequence**_ objects that make up the DIVs of this _**AnalysisType**_

### The _**CladeCollectionType**_ object
The _**CladeCollectionType**_ object links the data analysis-based objects to the data loading-based objects. I.e. it allows us to answer questions like, which _**DataSetSample**_ objects contained a given _**AnalysisType**_ object? There is one _**CladeCollectionType**_ object for every _**CladeCollection**_ that was found to contain a given _**AnalysisType**_ (e.g. see below).

```python
# if we start with a single instance of an AnalysisType object (like we currently have asigned
# to the at_var variable) we can ask the question, which samples contained this AnalysisType?

# get a QuerySet of the CladeCollectionType objects that associate with this AnalysisType
In [10]: cct_objects_var = CladeCollectionType.objects.filter(analysisTypeOf=at_var)

In [11]: cct_objects_var
Out[11]: <QuerySet [<CladeCollectionType: C3-C3gulf-C3c-C3aq>, <CladeCollectionType: C3-C3gulf-C3c-C3aq>, <CladeCollectionType: C3-C3gulf-C3c-C3aq>, <CladeCollectionType: C3-C3gulf-C3c-C3aq>]>

# get a QuerySet of the CladeCollection objects that associate with any one 
# of the CladeCollectionType objects found in this cct_objects_var QuerySet
In [12]: cc_objects_var = CladeCollection.objects.filter(CladeCollectionType__in=cct_objects_var)

In [13]: cc_objects_var
Out[13]: <QuerySet [<CladeCollection: A01>, <CladeCollection: A04>, <CladeCollection: A02>, <CladeCollection: A03>]>

# get a QuerySet of the data_sample objects that these CladeCollection_objects come from
In [14]: dss_objects_var = DataSetSample.objects.filter(CladeCollection__in=cc_objects_var)

In [15]: dss_objects_var
Out[15]: <QuerySet [<DataSetSample: A03>, <DataSetSample: A02>, <DataSetSample: A01>, <DataSetSample: A04>]>

# finally, let's see which DataSet objects these samples come from
In [16]: ds_objects_var = DataSet.objects.filter(DataSetSample__in=dss_objects_var)

In [17]: ds_objects_var
Out[17]: <QuerySet [<DataSet: Smith_testing>, <DataSet: Smith_testing>, <DataSet: Smith_testing>, <DataSet: Smith_testing>]>

# alternatively we can call the distinct() method to remove duplicates from the QuerySet
In [18]: ds_objects_var = DataSet.objects.filter(DataSetSample__in=dss_objects_var).distinct()

In [19]: ds_objects_var
Out[19]: <QuerySet [<DataSet: Smith_testing>]>
```
