This page details the core logic of the SymPortal analytical framework.

# Contents
* [A brief introduction to SymPortal](#a-brief-introduction-to-symportal)
    * [Overview](#overview)
    * [Resolving intra- and inter-genomic diversity: the central assumption](#resolving-intra--and-inter-genomic-diversity-the-central-assumption)
    * [The ITS2 type profile: the taxonomic unit of SymPortal](#the-its2-type-profile-the-taxonomic-unit-of-symportal)
    * [A community driven framework](#a-community-driven-framework)
    * [The database](#the-database)
* [The SymPortal relational database](#the-symportal-relational-database)
    * [Overview](#overview-1)
    * [Data loading-based objects](#data-loading-based-objects)
    * [Data analysis-based objects](#data-analysis-based-objects)
* [Data loading](#data-loading)
    * [Sequence quality control](#sequence-quality-control)
        * [mothur QC](#mothur-qc)
        * [blastn](#blastn)
        * [Size screening](#size-screening)
        * [MED decomposition](#med-decomposition)
    * [An introduction to the CladeCollection, DataSetSampleSequence and ReferenceSequence objects](#an-introduction-to-the-CladeCollection-DataSetSampleSequence-and-ReferenceSequence-objects)
    * [Naming of ITS2 sequences](#naming-of-its2-sequences)
    * [Data loading conclusion and output](#data-loading-conclusion-and-output)
* [Data analysis](#data-analysis)
    * [Overview](#overview-2)
    * [ITS2 type profile discovery](#its2-type-profile-discovery)
        * [Creation of initial profiles for testing](#creation-of-initial-profiles-for-testing)
        * [Searching for supported type profiles](#searching-for-supported-type-profiles)
        * [Artefact resolutions caused by the withinCladeCutoff](#artefact-resolutions-caused-by-the-withincladecutoff)
    * [ITS2 type profile assignment](#its2-type-profile-assignment)
    * [Multi-modal detection](#multi-modal-detection)
    * [Naming DIV ReferenceSequence objects](#naming-div-ReferenceSequence-objects)
    * [Identifying relations between Symbiodiniaceae taxonomic descriptions and ITS2 type profiles](#identifying-relations-between-symbiodiniaceae-taxonomic-descriptions-and-its2-type-profiles)
    * [Data analysis conclusion and output](#data-analysis-conclusion-and-output)
* [Appendix](#appendix)
    * [A.1 Determining supported profiles](#a1-determining-supported-profiles)
    * [A.2 Mitigating withinCladeCutoff artefact resolutions](#a2-mitigating-withincladecutoff-artefact-resolutions)
        * [Artefacts during the ITS2 type profile assignment phase](#artefacts-during-the-its2-type-profile-assignment-phase)
        * [Artefacts during the ITS2 type profile discovery phase](#artefacts-during-the-its2-type-profile-discovery-phase)


# A brief introduction to SymPortal
#### Overview
SymPortal is an analytical framework for phylogenetically resolving putative taxa within the Symbiodiniaceae using NGS data of the ITS2 amplicon. SymPortal makes use of the considerable intragenomic diversity found within every Symbiodiniaceae genome to achieve a resolution that matches that of hypervariable markers such as the chloroplastic psbAncr whilst maintaining a superior taxonomic breadth over which comparisons can be made. [[top]](#contents)

#### Resolving intra- and inter-genomic diversity: the central assumption
Because Symbiodiniaceae harbouring corals may associate with more than one taxon of Symbiodiniaceae both intragenomic and intergenomic sources of ITS2 sequence diversity may be present in coral-derived Symbiodiniaceae samples. As such, both intra- and inter-genomic sources of ITS2 sequence diversity may be present in samples. To identify set of sequences most likely derived from a single Symbiodiniaceae taxa, SymPortal works under a single biologically-derived assumption. Although corals may associate with multiple Symbiodiniaceae taxa simultaneously, within the same Symbiodiniaceae genus, corals more often than not associate with only one predominant Symbiodiniaceae taxa. As such, a set of Symbiodiniaceae ITS2 sequences found within a number of samples will become more likely to be representative of a single set taxon the more samples that set of sequences is found in. Put conversely, a set of Symbiodiniaceae ITS2 sequences found within a number of samples will become less likely to be representative of multiple taxa coincidentally harboured as similar abundances the more samples this set of sequences is found in. SymPortal therefore searches sets of Symbiodiniaceae ITS2 PCR amplicons amplified from Symbiodiniaceae-harbouring coral samples for sets of ITS2 sequences that are found across multiple samples. [[top]](#contents)

#### The ITS2 type profile: the taxonomic unit of SymPortal
Set of sequences are used to define the taxonomic unit of SymPortal, the ITS2 type profile. This ITS2 type profile is a genotype representative of a putative taxa. The sequences that are used to define these ITS2 type profiles are referred to as defining intragenomic [sequence] variants, or DIVs. [[top]](#contents)

#### A community driven framework
Because SymPortal relies on finding set of sequences in multiple samples, SymPortal's ability to resolve ITS2 type profiles is dependent on the number of samples available to any given analysis. As such SymPortal's ability to resolve increases with use. It is a community driven framework. As such, each new SymPortal analysis makes use of the sequencing information associated with not only the new samples, but all previously analysed samples as well. [[top]](#contents)

#### The database
To enable this functionality the SymPortal analysis integrates with a SQL database referred to as the SymPortal database. This database is used to store the sequencing information from every previously loaded dataset, and the results of analyses that have been run on these datasets. In order to cover the details of how data is loaded to the SymPortal database and how analyses are run an understanding of the structure of this relational database, and the objects (tables) that it holds is critical. [[top]](#contents)

# The SymPortal relational database
For additional general information on the SymPortal database as well as instructions on how to interact with the database programmatically please refer to the wiki page [Querying the SymPortal database](https://github.com/SymPortal/SymPortal_framework/wiki/Querying-the-SymPortal-database). [[top]](#contents)
## Overview
Figure 1, gives an overview of the database objects and their relations.

<p align="center">
<img src="https://github.com/didillysquat/symportal_wiki_assets/blob/master/db_schematic.svg" width="70%" height="70%">
</p>

**Figure 1.** Schematic representation of the database objects (tables; bold and italicized) and the attributes used to define relations to other objects of the database (plain text associated with objects). Arrows indicate relations between objects. The objects within the database can be separated into two groups, those concerned with loading of data to the SymPortal database (data loading objects), and those associated with performing data analyses (data analysis objects).

All of the database objects have attributes. The full list can be seen in the [models.py](https://github.com/SymPortal/SymPortal_framework/blob/master/dbApp/models.py) file.

All of the database objects are related to at least one other database object. Database objects can be queried according to these relationships. [[top]](#contents)

## Data loading-based objects
The data loading-based objects are:
* _**DataSet**_ - collection of samples usually from the same study. A _**DataSet**_ object will generally associate to multiple _**DataSetSample**_ objects, one for every sample of the loaded dataset.
* _**DataSetSample**_ - representative of a single sample. A _**DataSetSample**_ must be associated to a _**DataSet**_ object and unless it contains 0 Symbiodiniaceae sequences will be associated to multiple _**DataSetSampleSequence**_ objects (one for every distinct sequence of the _**DataSetSample**_). A _**DataSetSample**_ object will also be associated with one _**CladeCollection**_ object per clade represented in its collection of _**DataSetSampleSequence**_ objects. However, the summed abundance of the sequence representatives per clade must be greater than 200 for a _**CladeCollection**_ object to be created.
* _**CladeCollection**_ - collection of sequences of the same clade from a given sample with a summed abundance > 200. A _**CladeCollection**_ must be associated to a _**DataSetSample**_ and will be associated to one _**DataSetSampleSequence**_ object for every non-distinct sequence the collection represents. A _**CladeCollection**_ object may also be associated to a _**CladeCollectionType**_ object if a sub-set of the sequences associated to the _**CladeCollection**_ object have been evaluated to be representative of an ITS2 type profile during a SymPortal analysis. A _**CladeCollection**_ object will be related to one _**CladeCollectionType**_ object per ITS2 type profile identified from the sequences associated to the _**CladeCollection**_ and per SymPortal analysis. As such, this object, in conjunction to the CladeCollectionType object, link the data loading-based objects to the data analysis-based objects.
* _**DataSetSampleSequence**_ - a distinct ITS2 sequence found in a single sample. E.g. if the C3 sequence is returned from a sample 232 times, one DataSetSample sequence object will exist, rather than 232 separate objects. One DataSetSampleSequence object will exist for every distinct ITS2 sequence for every sample.
* _**ReferenceSequence**_ - an ITS2 sequence that may be found in multiple samples. The same single _**ReferenceSequence**_ object will represent both of two different C3 _**DataSetSampleSequence**_ objects each found in a separate sample. For example, if one sample 'A345' and a second sample 'A346' both returned the C3 sequence (abundances of 232 and 16890, respectively for each sample), the will be a _**DataSetSampleSequence**_ object for each of these sequence occurrences. However, each of these _**DataSetSampleSequence**_ objects will associate with the same single _**ReferenceSequence**_ object.
[[top]](#contents)

## Data analysis-based objects
The data analysis-based objects are:
* _**DataAnalysis**_ - An analysis that was run on a collection of **_DataSet_** objects
* _**AnalysisType**_ - An ITS2 type profile found in one or more _**CladeCollection**_
* _**CladeCollectionType**_ - An abstract object used to link the _**AnalysisType**_ and _**CladeCollection**_ objects. This object therefore represents the link between data loading-based and data analysis-based objects
[[top]](#contents)

# Data loading
Before any analyses are performed on samples, these samples must be converted from raw, demultiplexed Illumina reads to SymPortal database objects. Once this conversion is complete, this set of objects may be used in multiple SymPortal analyses but will remain unmodified. As such the inputted data/samples can be viewed separately from the analyses that are conducted on them. This section concerns this conversion from raw data to SymPortal database objects. [[top]](#contents)

### Data input format
SymPortal takes sets of demultiplexed, paired fastq.gz files as input with a forward and reverse read file for every sample.
This set of loaded files will be represented in the SymPortal database as an instance of a _**DataSet**_ object. [[top]](#contents)

## Sequence quality control
Quality control (QC) of these paired files is performed on a sample by sample basis rather than working on all sequences of all samples together.
Each sample contained within the DataSet object is represented in the SymPortal database as a DataSetSample object. Quality control of the sequences contained in each of the samples is performed using [mothur](https://www.mothur.org/), the [blast+ suite of executables](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download) and [minimum entropy decomposition](http://merenlab.org/software/med/) (MED). [[top]](#contents)

### mothur QC
The following steps are taken during the mothur-based processing:
* contiguous sequences are generated (make.contigs); 
* sequences are screened with maximum ambiguities allowed set to 0 and maximum homopolymer set to 5;
* sequences are ‘uniqued’ (distinct sequences identified); 
* singletons and doublets are removed;
* amplicons are _in silico_ PCRed using the SymVar primer pair (Hume, et al. 2018) allowing 2 forward differences and 2 reverse differences to the primers; 
* sequence direction is assessed and sequences are reverse complimented as necessary.
[[top]](#contents)

### blastn
#### Primary screening
The blastn programme from the blast+ suite of executables is used to identify sequence as Symbiodiniaceae or non-Symbiodiniaceae. On a sample by sample basis every sequence of the sample is run against the [symClade.fa](https://github.com/SymPortal/SymPortal_framework/blob/master/symbiodiniaceaeDB/symClade.fa)-based blast database. 

If a sequence has an identity greater than 80% and a coverage greater than 95% to any sequence in the reference database, it is assumed to be Symbiodiniaceae in origin. [[top]](#contents)

#### Secondary screening (remote SymPortal only)
Sequences that fall below either of these thresholds are put into a bin for further taxonomic identification (this only happens on the remote instance of the SymPortal framework as access to the entire NCBI ‘nt’ database is required; as are the computational resources required to load the ‘nt’ database into memory).

In this process, the binned sequences are run against the [NCBI’s ‘nt’ database](ftp://ftp.ncbi.nlm.nih.gov/blast/db/). The 10 closest matches are identified. If 4 or more of the matches are taxonomically annotated as either Symbiodinium or Symbiodiniaceae, the percentage coverage is above 95%, and the percentage identity match is above 60%, then this sequence is considered Symbiodiniaceae in origin (sequences must also be between 184 and 310bp in length; more below).

Importantly, all sequences identified as Symbiodiniaceae in origin at this stage are added to [the symClade.fa fasta](https://github.com/SymPortal/SymPortal_framework/blob/master/symbiodiniaceaeDB/symClade.fa) and the related database objects are remade. The screening of the sequences is then repeated iteratively until no new Symbiodiniaceae sequences are found. Sequences deemed to be Symbiodiniaceae in origin are carried forwards in the analysis. Those sequences deemed to be non-Symbiodiniaceae in origin are written to disk (in the directory of the paired fastq.gz files) for access by the user. [[top]](#contents)

### Size screening
After taxonomic screening Symbiodiniaceae sequences are size screened. This is done with hard cut-offs that were determined empirically as 50 bp +- the average size of the smallest and largest clades (clade A 234 bp, cladeB 266). These cutoffs are max=310, min=184. At this stage, the Symbiodiniaceae sequences are written to disk separated by taxonomic clade (A-I) in preparation for MED analysis. [[top]](#contents)

### MED decomposition
The aim of the minimum entropy decomposition (MED) in the SymPortal pipeline is to identify MED nodes within a given set of sequences and assign each sequence within the dataset to one of these MED nodes.
In practice, this means that sequences that contain uncommon SNPs, that may otherwise remain unused in the analysis, may count towards the abundance of a more common sequence.
For a more detailed description of how MED nodes are derived, please see the excellent explanation in the [MED manuscript](https://www.nature.com/articles/ismej2014195).
In brief, MED nodes are determined by looking at each nucleotide position in the set of sequences, and seeing which of these positions are most informative in differentiating between the sequences of the dataset.
In practice, the MED nodes resulting from a decomposition analysis are often the more common sequences from the dataset.
Performing a MED analysis will usually decrease the number of unique sequences in the dataset.
As such, advantages to computation are also gained from performing a decomposition.

A [MED decomposition is run](https://www.nature.com/articles/ismej2014195) using a dynamic M value set as the largest of 4 or 0.004 * the number of sequences being decomposed. MED nodes are read in from the analysis output and are eventually used to create the _**DataSetSampleSequence**_ and _**ReferenceSequence**_ objects of the database. However, before we take a closer look at these two objects we must first take a closer look at the _**CladeCollection**_ object. [[top]](#contents)

## An introduction to the _**CladeCollection**_, _**DataSetSampleSequence**_ and _**ReferenceSequence**_ objects
Broadly speaking, in the field of Symbiodiniaceae taxonomy (specifically Symbiodiniaceae phylogenetics) all Symbiodiniaceae taxa defined using the ITS2 marker are resolved at, or below, the clade level. Therefore, no Symbiodiniaceae taxa defined with the ITS2 markers may contain intragenomic variants from multiple clades (although multiple Symbiodiniaceae taxa from different clades may reside in a single host). As such, SymPortal subdivides the ITS2 amplicon sequences found in every sample into clade groupings. SymPortal will only attempt to discover ITS2 type profiles (the taxonomic unit of resolution outputted from SymPortal analyses) from any such sample's clade grouping if it contains more than 200 sequences. Any cut-off lower than this may lead to an inability to detect defining intragenomic variants due to insufficient sequencing depth rather than true biological absence . Each collection of these clade grouped sequences from a given sample is represented in the SymPortal database as a _**CladeCollection**_. Given that an analysis will not attempt to search a clade group where the total abundance of the constituent sequences is not above 200, per sample, _**CladeCollection**_ objects will only be made for clade-separated groups of sequences above this threshold. E.g. if a sample contains 1980 clade C sequences, 42192 clade D sequences and 124 clade A sequences, it will have a _**CladeCollection**_ object for each of the clade C and clade D sequences but there will not be a _**CladeCollection**_ object representing the clade A sequences. The sample, will contain two clade collections, despite harbouring representative sequences from three of the Symbiodiniaceae clades.

An instance of a _**CladeCollection**_ will contain a number of ITS2 amplicon sequences. To reduce information redundancy, multiple occurrences of the same sequence associated with a _**CladeCollection**_ are stored in a single object. For example, 100 C3 sequences found in a _**CladeCollection**_ will be represented as a single sequence instance found 100 times rather than 100 sequence instances. As well as being found multiple times within the same sample, sequences will be found in common between many different samples. For example, the previously mentioned C3 sequence is found globally. To minimise information redundancy, information specific to an instance of a sequence, e.g. which _**CladeCollection**_ it was found in and at what abundance it was found at, is stored separately from the sequence information e.g. the nucleotide sequence, the clade, and the sequence name. The _**CladeCollection**_-specific object is the _**DataSetSampleSequence**_ whilst the general sequence information is the _**ReferenceSequence**_ object. This concept is illustrated in figure 2.

<p align="center">
<img src="https://github.com/didillysquat/symportal_wiki_assets/blob/master/sequenceNaming_noCC.svg" width="50%" height="50%">
</p>

**Figure 2.** Schematic representation of the relationship between the _**DataSetSample**_, _**CladeCollection**_, _**DataSetSampleSequence**_ and _**ReferenceSequence**_ objects within the context of minimising redundancy when storing sequence information.
[[top]](#contents)

## Naming of ITS2 sequences
Due to the massive diversity of ITS2 sequences that have already been loaded into to the SymPortal database, not all sequences are given names. Only those sequences that are used in the definition of ITS2 type profiles (i.e. DIVs) are named. This naming process currently only happens in the remote version SymPortal to prevent disagreement with novel sequences named by local instance. Given that only those sequences that are used to define ITS2 type profiles are named, the naming process doesn't happen during data loading but rather at the end of a data analysis. This is due to the fact that it is impossible to know whether any novel sequences encountered (those sequences not already in the SymPortal database) during data loading will be used to define ITS2 type profiles before a data analysis has been run. However, during data loading, each of the MED nodes output from the MED analysis are checked against the current ReferenceSequence objects held in the SymPortal database. If the MED node sequences already match one of sequences of an existing ReferenceSequence, the DataSetSampleSequence generated from this MED node will be associated to this ReferenceSequence. Importantly, when looking for matches to the output MED nodes, subsetting is taken into account. For example, if a MED node sequence is AGGATGCA and there is a _**ReferenceSequence**_ object with a sequence sequence of GGATGCA then these will be considered a match, and the _**DataSetSampleSequence**_ generated will be associated to the _**ReferenceSequence**_ with the GGATGCA sequence. If there is no match for a given MED node sequence, a new _**ReferenceSequence**_ object is created. This _**ReferenceSequence**_ will not have a name. Unnamed _**ReferenceSequence**_ objects are referred to by their unique identifier (UID). [[top]](#contents)

## Data loading conclusion and output
Once MED nodes have been used to generate the _**DataSetSampleSequence**_ objects, that are in turn associated to the _**ReferenceSequence**_, _**CladeCollection**_, and _**DataSetSample**_ objects, that are all associated to a single _**DataSet**_ object, data loading is complete.

The items of a standard output of a data loading are:
* count table of the _**DataSetSampleSequence**_ objects as relative abundances of each _**DataSetSample**_ object
* count table of the _**DataSetSampleSequence**_ objects as absolute counts
* .fasta file containing the sequences of each of the _**ReferenceSequence**_ objects associated to each _**DataSetSample**_ object reported in the above count tables
* .png stacked bar plot of the _**DataSetSampleSequence**_ objects found in each of the _**DataSetSample**_ objects in the data loading
* .svg stacked bar plot of the _**DataSetSampleSequence**_ objects found in each of the _**DataSetSample**_ objects in the data loading
* pre-MED Symbiodiniaceae sequence split by clade and _**DataSetSample**_
* non-Symbiodiniaceae sequences split by _**DataSetSample**_
* Bray-curtis or Unifrac calculated between sample distances separated by clade
* principal coordinate analysis (PCoA) coordinates of the calculated distances for all samples
* .png ordination plot of the PCoA coordinates
* .svg ordination plot of the PCoA coordinates
[[top]](#contents)

# Data analysis
## Overview
A SymPortal data analysis is the process in which ITS2 type profiles are predicted for a selection of _**DataSet**_ objects and their associated samples and sequences. A SymPortal data analysis can be divided into two phases: ITS2 type profile discovery and ITS2 type profile assignment. 

Briefly, in the discovery phase, sets of sequences found in samples are searched for in all other samples to identify sets of sequences as large as possible that are found in common between as many samples as possible. Sets of sequences that are shared between a number of samples greater than a set minimum threshold are used to define ITS2 type profiles. That is, for each set of sequences, each sequence becomes a DIV for the ITS2 type profile being defined. Also the maximum and minimum relative abundances of each DIV (across all of the samples in which the set of sequences in question was found) is assigned to the ITS2 type profile and used for identifying the ITS2 type profile in the ITS2 type profile assignment phase.

In the assignment phase, every _**CladeCollection**_ (every sample) is searched to see whether the DIVs of the ITS2 type profiles identified in the discovery phase can be found, and if so, whether the relative abundances at which these DIVs are found are within the defining relative abundances of the ITS2 type profile in question. A more detailed description of the discovery and the assignment phases are given below. [[top]](#contents)

## ITS2 type profile discovery
The purpose of ITS2 type profile discovery is to find a set of sequences from the loaded _**DataSetSample**_-associated _**CladeCollection**_ objects where each set of sequences is as large as possible whilst still maintaining the minimum level of support (number of _**CladeCollection**_ objects the set of sequences is found in). Support is quantified as the number of _**CladeCollection**_ objects in which the set of sequences is found. Currently a set of sequences must be found in at least 4 **_CladeCollection_** objects to be considered supported and therefore go on to be used to define an ITS2 type profile. Each _**CladeCollection**_ can only count towards the support of one ITS2 type profile. An easy way to think about this is that a putative ITS2 type profile is assigned to a _**CladeCollection**_ in type discovery. [[top]](#contents)

### Creation of initial profiles for testing
For each _**CladeCollection**_ in the analysis, an initial profile is identified, which will then be tested to see if it is supported, i.e. found in other _**CladeCollection**_ objects. Not all sequences in a _**CladeCollection**_ are used to create this initial profile rather, only sequences found at a relative abundance above 3% are considered (relative to the total number of sequences in the _**CladeCollection**_). This 3% cutoff is referred to as the _withinCladeCutoff_. The 3% value of the _withinCladeCutoff_ has been empirically determined. Higher values begin to limit resolving power. Lower values quickly increase the number of sequences included in the initial type profiles. This increases computational effort considerably, reduces the probability of finding profiles in common between samples, and increases the probability of non-discovery of DIVs due to sequencing depth artefacts rather than true biological absence. [[top]](#contents)

### Searching for supported type profiles
The above process generates a list of initial type profiles, one for each _**CladeCollection**_. For each putative type profile the number of _**CladeCollection**_ it was found in and the most abundant sequence of each _**CladeCollection**_ it was found in (referred to as the majority sequence or majSeq) are kept track of. Two initial profiles are considered identical if they contain the same set of DIVs, i.e. the abundance of DIVs is not taken into account at this point.

Searching for support for the above list of initial profiles is done clade by clade, i.e. supported types from clade A are determined first, then clade B etc. You might imagine that determining support for the list of profiles above is simple and would follow the following logic: for every putative type profile found, see how many _**CladeCollection**_ it was found in, if enough, consider this type profile supported. However, a large number of initial profiles will not gain support from this method alone, let’s call these profiles ‘unsupported’. SymPortal works with these ‘unsupported’ profiles by evaluating permutations of shorter subsets of the profiles’ sequences (essentially collapsing them) until additional support is found. See section [A.1 Determining supported profiles](#A1-determining-supported-profiles) for further detail.

Once a list of supported profiles has been generated, these profiles are represented by _**AnalysisType**_ objects in the database.

Each _**AnalysisType**_ has a name that is made up of the defining intragenomic variants. How each of these DIVs is named will be covered later, but the format of the _**AnalysisType**_ name will be explained here. The DIVs in a _**AnalysisType**_ name are listed in order of total abundance across all the _**CladeCollection**_ objects the _**AnalysisType**_ was found in. For example, a typical _**AnalysisType**_ name might look like, C3-C3a-C3cc, where C3 is the most abundant sequence found and C3cc the least. In this example, C3 was the most abundant sequence (majSeq) of the three DIVs in each of the _**CladeCollection**_ objects the _**AnalysisType**_ was found in. In some cases, the most abundant DIV of a type might vary from _**CladeCollection**_ to _**CladeCollection**_. For example, let’s examine the _**AnalysisType**_ C3/C3c-C3cc. This _**AnalysisType**_ was found in 10 _**CladeCollection**_ objects. In 7 of the _**CladeCollection**_ objects, C3 was the most abundant sequence (majSeq) of the three DIVs. However, in 3 of the _**CladeCollection**_ objects, C3c was the most abundant. This so-called co-dominance is denoted by the ‘/’. Co-dominant DIVs are always listed in the order of the number of _**CladeCollection**_ objects they are the majSeq in. After the co-dominant sequences have been listed in a name, the other DIVs are listed in order of total abundance as described in the first naming example. [[top]](#contents)

### Artefact resolutions caused by the withinCladeCutoff
As discussed [above](#creation-of-initial-profiles-for-testing), implementing a withinCladeCutoff has many benefits however, it can also introduce resolution artefacts (the presence or absence of ITS2 type profiles caused solely by the use of the withinCladeCutoff). These artefacts may happen either during [ITS2 type profile discovery](#ITS2-type-profile-discovery) or [ITS2 type profile assignment](#ITS2-type-profile-assignment). SymPortal implements logic specifically designed to mitigate these artefact resolutions at two points: directly after the ITS2 type profile discovery phase and during ITS2 type profile assignment. For further detail, please see [A.2 Mitigating withinCladeCutoff artefact resolutions](#A2-mitigating-withincladecutoff-artefact-resolutions). [[top]](#contents)

## ITS2 type profile assignment
In ITS2 type profile assignment each of the discovered _**AnalysisType**_ objects is searched for within the _**CladeCollection**_ objects. Each _**CladeCollection**_ may contain more than one _**AnalysisType**_ so long as the _**AnalysisType**_ objects in question do not have DIVs in common. [[top]](#contents)

### Type profile assignment - Logic
Within each _**CladeCollection**_, every _**AnalysisType**_ of the corresponding clade is searched for. An _**AnalysisType**_ is found within a _**CladeCollection**_ if the _**CladeCollection**_ contains the DIVs that define the _**AnalysisType**_ within the relative abundance ranges defined for that _**AnalysisType**_ during the ITS2 type profile discovery phase (explained below; except for the relaxed lower limits implemented due to artefact mitigation in unlocked DIVs; see [A.2 Mitigating _withinCladeCutoff_ artefact resolutions](#A2-mitigating-withincladecutoff-artefact-resolutions)). For each DIV within each _**AnalysisType**_ this relative abundance range is simply the max and min relative abundance that the DIVs were found at in the initial supporting _**CladeCollection**_ objects. [[top]](#contents)

> e.g. when searching for _**AnalysisType**_ C3-C3a-C3cc in _**CladeCollection**_ 'Example1':
> 1. Determining maximum and minimum relative abundances for each DIV in the _**AnalysisType**_ by examining supporting CladeCollection objects.
> * a) the abundances of the _**AnalysisType**_ object's DIVs are summed
>
> || C3 | C3a | C3cc | C3ab | C3d | C3t | C3z | Total seqs | DIV seqs |
> | --- | --- | --- | --- |--- | --- |--- | --- |--- | --- |
> | supporting _**CladeCollection**_ 1 | **1002** | **220** | **198** | 0 | 9 |23 | 0 | 1453 | 1221 |
> | supporting _**CladeCollection**_ 2 | **989** | **228** | **192** | 9 | 8 |0 | 12 | 1438 | 1209 |
> | supporting _**CladeCollection**_ 3 | **999** | **213** | **178** | 21 | 0 |7 | 8 | 1426 | 1190 |
> | supporting _**CladeCollection**_ 4 | **1023** | **198** | **199** | 0 | 4 |0 | 2 | 1426 | 1220 |
> | supporting _**CladeCollection**_ 5 | **1333** | **190** | **191** | 4 | 0 |6 | 5 | 1729 | 1514 |
> | supporting _**CladeCollection**_ 6 | **829** | **170** | **193** | 0 | 18 |23 | 0 | 1210 | 992 |
>
> * b) the relative abundances are calculated as: the DIV abundances / DIV seqs total (NOT the total seqs of the _**CladeCollection**_).
> * c) the maximum and minimum relative abundances (emboldened) are associated to the _**AnalysisType**_ and used in ITS2 type profile assignment.
> 
> |  | C3 | C3a | C3cc |
> | --- | --- | --- | --- |
> | supporting _**CladeCollection**_ 1 | 0.66 | 0.18| 0.16 |
> | supporting _**CladeCollection**_ 2 | 0.65| **0.19** | 0.16 |
> | supporting _**CladeCollection**_ 3 | 0.67| 0.18| 0.15 |
> | supporting _**CladeCollection**_ 4 | 0.67 |0.16 | 0.16 |
> | supporting _**CladeCollection**_ 5 | **0.75 ** | **0.13** | 0.13 |
> | supporting _**CladeCollection**_ 6 | **0.73** | 0.17 |0.19|
> 
> 2. Check to see if _**CladeCollection**_ 'Example1' contains all DIVs within the maximum and minimum relative abundances of the _**AnalysisType**_.
> * a) DIVs of the _**AnalysisType**_ in the _**CladeCollection**_ are summed
> 
> |  | C3 | C3a | C3cc | C3ab | C3d | C3t | C3z | Total seqs | DIV seqs |
> | --- | --- | --- | --- |--- | --- |--- | --- |--- | --- |
> | Example1 | **751** | **210** | **180** | 12 | 121 |0 | 0 | 1274 | **1141** |
> 
> * b) the relative abundances of the _**AnalysisType**_ in question's DIV sequences for _**CladeCollection**_ 'Example1' are calculated
> 
> |  | C3 | C3a | C3cc |
> | --- | --- | --- | --- |
> | Example1 | 0.66 | 0.18 | 0.16 |
> 
> Result: _**AnalysisType**_ C3-C3a-C3cc _is_ found in **_CladeCollection_** 'Example1' as the **_CladeCollection_** object's relative abundances are within the maximum and minimum relative abundances of the **_AnalysisType_**.

Following the above logic several _**AnalysisType**_ objects that share the same DIVs may be found in a single _**CladeCollection**_. However, SymPortal does not allow _**AnalysisType**_ objects that have DIVs in common to be associated to the same _**CladeCollection**_. SymPortal will always associate the _**AnalysisType**_ that covers the greatest number of sequences for the given _**CladeCollection**_ rather than an _**AnalysisType**_ that covers more DIVs of the _**CladeCollection**_ object's sequences.

> e.g. when checking whether the _**AnalysisType**_ objects, C3-C3a-C3cc, C3-C3a-C3dd or C3-C3a should be associated to _**CladeCollection**_ 'Example1':
> 
> Check to see which _**AnalysisType**_ objects' DIVs cover the largest proportion of sequences in _**CladeCollection**_ 'Example1'.
> 
> Abundance of DIVs in _**CladeCollection**_ 'Example1':
>
> |  | C3 | C3a | C3cc | C3ab | C3d | C3t | C3z | Total|
> | --- | --- | --- | --- |--- | --- |--- | --- |--- |
> | C3-C3a-C3cc | **751** | **210** | **180** | 12 | 121 |0 | 0 | 1141 |
> | C3-C3a-C3d | **751** | **210** | 180 | 12 | **121** |0 | 0 | 1082 |
> | C3-C3a | **751** | **210** | 180 | 12 | 121 |0 | 0 | 961 |
> 
> _**AnalysisType**_ C3-C3a-C3cc represents the largest proportion of _**CladeCollection**_ 'Example1's sequences and is associated to the _**CladeCollection**_. The other two _**AnalysisType**_ objects are not.

## Multi-modal detection
The sequencing depth and coverage of next-generation amplicon sequencing allows for ITS2 type profiles that have identical profiles to be differentiated according to differences in the relative abundances of their DIVs. [[top]](#contents)

### Multi-modal detection - Logic
For each DIV within each _**AnalysisType**_ a histogram of the relative abundance for each occurrence of the DIV in question is plotted (relative abundance bins on the x axis, frequency on the y axis). It is then smoothed using kernel density estimation (kde) and multimodal character is searched for. If multimodal character is found, and there is sufficient difference between the relative abundance modes (x axis difference) and mode frequencies are not too dissimilar (sufficient similarity in the y axis of modes) the single _**AnalysisType**_ will be divided into two separate types (sorted by the _**CladeCollection**_ objects found in each mode). Both the required difference between the x axis values of the modes (xmax - xmin must be > 0.7), and the similarity in the y value of the modes (ymin/ymax must be > 0.85) have been empirically determined to be conservative, i.e. to minimise _**AnalysisType**_ splitting.

e.g. when assessing DIV D1 in _**AnalysisType**_ D1/D4-D6-D5 for multimodal properties:
1. Plot relative abundance of DIV D1 in each of the supporting _**CladeCollection**_ objects of D1/D4-D6-D5

<p align="center">
<img src="https://github.com/didillysquat/symportal_wiki_assets/blob/master/multi_modal_detection_1.svg" width="50%" height="50%">
</p>

2a. Smooth histogram using kernel density estimation
2b. Detect presence of modes
2c. Identify sufficient separation between nodes (x axis)
2d. Identify sufficient similarity of mode frequencies (y axis)

<p align="center">
<img src="https://github.com/didillysquat/symportal_wiki_assets/blob/master/multi_modal_detection_2.svg" width="50%" height="50%">
</p>

3. Split _**AnalysisType**_ to create two new _**AnalysisType**_ objects which are supported by _**CladeCollection**_ objects belonging to each of the respective modes

<p align="center">
<img src="https://github.com/didillysquat/symportal_wiki_assets/blob/master/multi_modal_detection_3.svg" width="50%" height="50%">
</p>

[[top]](#contents)

## Naming DIV _**ReferenceSequence**_ objects
SymPortal gives an alpha-numeric name to every _**ReferenceSequence**_ object that is used in an _**AnalysisType**_, i.e. for each DIV. In this naming scheme, the first letter is determined by the Symbiodiniaceae clade (A-I) followed by further alphanumeric identifiers, for example C3a, D1ab, D5ca. SymPortal maintains agreement with common previously identified sequences from the literature, e.g. D1, D4, C3, C15 etc. SymPortal does not aim to maintain agreement with all Symbiodiniaceae ITS2 sequences present in GenBank due to complications caused by: a lack of standardised Symbiodiniaceae ITS2 sequence nomenclature system (e.g. C15a C15b... vs. C15.1, C15.2...), variation in the size of the ITS2 region analysed in phylogenetic analyses (often including parts of the 5.8S and 28S), and a confusion between sequences being named after the ‘types’ they define rather than their specific intragenomic variants’ names (D1 and D1a[D4] sequences making up the D1a[D1-4] type, now formally, _D. trenchii_). If a _**ReferenceSequence**_ being named by SymPortal is not found in the list of common sequences, it is named according to its closest phylogenetically basal relative, with an appended unique alpha combination. E.g a novel sequence with closest match to sequence C15, would be named C15b if C15a had already been used by SymPortal in its naming system or if C15a was in the list of commonly found sequences. [[top]](#contents)

## Identifying relations between Symbiodiniaceae taxonomic descriptions and ITS2 type profiles
The degree to which formal Symbiodiniaceae species descriptions utilise ITS2 sequence information varies, from multiple species sharing the same single majority ITS2 sequence (e.g. _S. natans_ & _S. tridacnorum_ with A3, _B. minutum_ & _B. antillogorgium_ & _B. pseudominutum_ with B1) to species-specific intragenomic sequence identifiers, e.g. the C3gulf intragenomic variant that identifies _C. thermophilum_. Given that SymPortal’s approach offers superior taxonomic resolution and sequence identification to previous approaches it is able to further resolve previous ITS2 profiles, e.g. D1-4, D1-D4-D6, C3-C3gulf, to a greater resolution. As such, the new, higher resolution ITS2 type profiles cannot strictly be associated to specific formal definitions that were undertaken using lower resolution approaches. However, it is useful to be able to correlate which species descriptions correlate to which of SymPortal’s outputted ITS2 type profiles. If a SymPortal profile contains all the DIVs that were used in a formal Symbiodiniaceae species description, SymPortal will associate this species to the outputted profile. This is for purposes of convenience and the responsibility of assessing whether the profile is likely representative of a formally described species lies with the researcher. [[top]](#contents)

## Data analysis conclusion and output
The end result of a SymPortal analysis will be the creation of a set of SymPortal database sequences that represent the prediction of ITS2 type profiles within a collection of _**DataSet**_ objects. This will contain at least one _**DataAnalysis**_ object to which an _**AnalysisType**_ object will be associated for every ITS2 type profile detected. A _**CladeCollectionType**_ object will be generated for every instance of an _**AnalysisType**_ identified in a _**CladeCollection**_ and represents the link between the data analysis and data loading objects.

The items of a standard output from a data analysis are:
* count table of the _**DataSetSampleSequence**_ objects as relative abundances of each _**DataSetSample**_
* count table of the _**DataSetSampleSequence**_ objects as absolute counts
* count table of the predicted _**AnalysisType**_ objects as relative abundances of each _**DataSetSample**_
* count table of the predicted _**AnalysisType**_ objects as absolute counts
* .fasta file containing the sequences of each of the _**ReferenceSequence**_ objects associated to each _**DataSetSample**_ object reported in the above count tables
* .png stacked bar plot of the _**DataSetSampleSequence**_ objects found in each of the _**DataSetSample**_ objects in the data analysis
* .svg stacked bar plot of the _**DataSetSampleSequence**_ objects found in each of the _**DataSetSample**_ objects in the data analysis
* .png stacked bar plot of the _**AnalysisType**_ objects found in each of the _**DataSetSample**_ objects in the data analysis
* .svg stacked bar plot of the _**AnalysisType**_ objects found in each of the _**DataSetSample**_ objects in the data analysis
* Bray-curtis or Unifrac calculated between sample distances separated by clade
* Bray-curtis or Unifrac calculated between ITS2 type profile distances separated by clade
* principal coordinate analysis (PCoA) coordinates of the calculated distances for all samples
* principal coordinate analysis (PCoA) coordinates of the calculated distances for all ITS2 type profiles
* .png ordination plot of the PCoA coordinates (samples and ITS2 type profiles)
* .svg ordination plot of the PCoA coordinates(samples and ITS2 type profiles)
[[top]](#contents)

# Appendix
## A.1 Determining supported profiles
back to [searching for supported type profiles](#searching-for-supported-type-profiles)

Initial profiles are processed in order of length (the number of sequences they contain). Each unique profile is firstly checked to see how many _**CladeCollection**_ objects it was found in. If it was found in >=4 _**CladeCollection**_ objects, it is deemed supported. It is added to a list of supported profiles, each of which will become an instance of an _**AnalysisType**_ (ITS2 type profile). If for all of the CladeCollections in the analysis, all profiles of this length (n) are supported then the process continues with the next smallest profile (n-1).

> e.g. if initial profile C3-C3ab-C1c-C1cc-C3dv is found in 6 CladeCollection objects, this profile will become an _**AnalysisType**_ 

However, if there are profiles of length n, that have not been identified in a sufficient number of _**CladeCollection**_ objects, profile collapse begins. Firstly, profiles of length n-1, where n is the current length of profile we are assessing, are tested to see if they contain the same sequences as the profiles of length n. If they do, and the majority sequences (most abundant sequence of the _**CladeCollection**_ object) of the length n profiles are found in the n-1 profiles, the n profile is collapsed to the n-1 profile. _**CladeCollection**_ objects associated with the the length n profiles are transferred to the n-1 profile. Essentially the length n profiles ceases to exist. 

> e.g. if initial profiles C3-C3ab-C1c-C1cc-C3fg (found in 2 _**CladeCollection**_ objects) and C3-C3ab-C1c-C1cc (found in 1 _**CladeCollection**_ object) exist, the first profile, will be collapsed into the second.   C3‑C3ab-C1c-C1cc-C3fg will cease to exist and C3-C3ab-C1c-C1cc will now be associated to 3 CladeCollection objects.

If after this process there are still length n profiles remaining that have not been associated to n-1 profiles, SymPortal will attempt to collapse these n length profiles into novel n-1 length profiles that can be derived from the subsets of the length n profiles themselves (the subset collapsed to must contain the majority sequence of the initial length n profile; the novel subsets must be found in at least two of the uncollapse length n profiles).

> e.g. if the following length n initial profiles exist (number of _**CladeCollection**_ objects found in shown in parentheses) that have not been associated with any other n-1 profiles yet:
> * C3-C3ab-C1c-C1cd-C3fg (1),  
> * C3-C3ab-C1c-C1cg-C3fg (2),
> * C3-C3ab-C1c-C1p-C3fg (1),
> * C3-C3ab-C1c-C1f-C3fg (1)
> All four initial profiles will be collapsed to the novel n-1 length profile C3-C3ab-C1c-C3fg. Incidentally, this profile will be supported (by 5 _**CladeCollection**_ objects) and will eventually become an _**AnalysisType**_.

If all profiles of length n have been collapsed to n-1 length profiles the entire profile support process restarts with the next smallest profiles. If there are profiles remaining that were unable to be collapsed, these profiles remain and are reconsidered in the next iteration where they will be attempted to be collapsed to profiles that are n-2 in length. This entire process continues until n=2. Profiles of length 2 and profiles that have not been able to be collapsed of length > 2 will be collapsed to their majority sequence.

> e.g. if profiles:
> * C8-C9-C8b-C8dc-C8sc (2)
> * C8-C6 (1)
> have not been collapsed, the profile C8 will eventually become an _**AnalysisType**_.

back to [searching for supported type profiles](#searching-for-supported-type-profiles) [[top]](#contents)

## A.2 Mitigating _withinCladeCutoff_ artefact resolutions
back to [Artefact resolutions caused by the _withinCladeCutoff_](#artefact-resolutions-caused-by-the-withincladecutoff)

Artefacts resolutions due to the _withinCladeCutoff_ may occur either in ITS2 type profile assignment or during ITS2 type profile discovery. To introduce the theory behind the generation of artefact ITS2 type profiles we will first discuss the ITS2 type profile assignment cases. [[top]](#contents)

### Artefacts during the ITS2 type profile assignment phase
Consider an ITS2 type profile of C3a-C3ab-C3ac-C3d. Let’s consider that this type profile has been found in 6 corals, and that we know the true relative abundances of each of the DIVs in these corals, by some means other than SymPortal. In all of the corals each of the DIVs has a relative abundance above 5% (i.e. 2% clear of the required 3% _withinCladeCutoff_), except for the C3d DIV. Its relative abundances are 0.06, 0.05, 0.04, 0.038, 0.028, 0.025. In this instance, the relative abundances of the DIV spans the 0.03 (3%) _withinCladeCutoff_. 

Following the type profile discovery logic, C3a-C3ab-C3ac-C3d is a supported profile and thus becomes a _**AnalysisType**_ object. However, in our above example, 2 out of the 6 coral samples will not have gone towards supporting this _**AnalysisType**_ due to their C3d sequence relative abundances being below the 0.03 threshold. In [ITS2 type profile assignment](#its2-type-profile-assignment) _**AnalysisType**_ objects are found in a _**CladeCollection**_ object only if the DIVs of the _**AnalysisType**_ are present, and at relative abundances within the range of those found in the initial supporting _**CladeCollection**_ objects. For example, the C3a-C3ab-C3ac-C3d was created, and was supported by four _**CladeCollection**_ objects where the C3d DIV relative abundances were 0.06, 0.05, 0.04, 0.038. Therefore, in type profile assignment, as well as meeting all other requirements, a _**CladeCollection**_ must contain the C3d DIV at a relative abundance of between 0.038 and 0.06. As such the _**CladeCollection**_ objects that contained this DIV at 0.028 and 0.025 will not be assigned this _**AnalysisType**_. 

The purpose of the _withinCladeCutoff_ is to identify which sequences (e.g. C3, C3ab, C3ac, C3d) become DIVs for ITS2 type profiles, and not to affect which instances of sequences (e.g. a C3d at 0.038 or 0.028) are included. Such exclusion cases thus represent an artefact. To prevent such artefacts, the lower relative abundance limits are lowered to 0.005 (0.5%) for any DIV that has been found at below 0.05 (5%) and is therefore likely symptomatic of there being further DIVs below the 3% cutoff that would otherwise be excluded. Any DIV that has instances below the 5% relative abundance is referred to as an ‘unlocked’ DIV. 

To continue our example, considering specifically the C3d DIV of the ITS2 profile C3a-C3ab-C3ac-C3d, the relative abundance of this DIV in the four supporting _**CladeCollection**_ objects was 0.06, 0.05, 0.04, 0.038. Because at least one of these is at or below 0.05, a lowered relative abundance limit of 0.005 is used for the C3d DIV; it is unlocked. 

The maximum and minimum allowable abundance at which each _**AnalysisType**_ object's DIVs must be found at in order for that _**AnalysisType**_ to be found in a given _**CladeCollection**_ is defined in the ITS2 type profile discovery phase. These maximum and minimum abundances are defined according to relative abundances of the DIV's in the _**CladeCollection**_ objects the DIVs were found in during the ITS2 type profile discovery phase  (see section [Type profile assignment – Logic](#type-profile-assignment---logic)). Therefore, after initial supported types have been discovered, each _**CladeCollection**_ object from the analysis is checked against each _**AnalysisType**_ again, this time allowing DIV _withinCladeCutoffs_ of 0.005 for DIVs that have been ‘unlocked’. In this way, some initial types will gain _**CladeCollection**_ support, whilst others may lose support. The support of some types will remain unchanged.

To complete our example, the _**CladeCollection**_ objects that contained the C3d DIV at 0.028 and 0.025 would not have originally supported the C3a-C3ab-C3ac-C3d _**AnalysisType**_. However, after the checking of all _**CladeCollection**_ objects against each **_AnalysisType_** again, taking into account the unlocked DIVs’ lower _withinCladeCutoffs_, these _**CladeCollection**_ objects would move from supporting whichever _**AnalysisType**_ they had been associated with to the C3a-C3ab-C3ac-C3d _**AnalysisType**_. The unlocked DIVs and associated 0.005 cut-off are also used in type profile assignment. The corals that contained the C3d DIV at 0.028 and 0.025 will therefore have this type assigned to them. [[top]](#contents)

### Artefacts during the ITS2 type profile discovery phase
As well as creating artefacts at the ITS2 type profile assignment phase, the _withinCladeCutoff_ can also cause artefacts in ITS2 type discovery. In a small number of cases, two _**AnalysisType**_ objects will be created to represent sequence sets that would best be represented by a single _**AnalysisType**_ due to DIVs occurring across the _withinCladeCutoff_ boundary. 

For example, types D1-D17-D6-D17b and D1-D17-D6-D2 may exist. In the _**CladeCollection**_ object initially supporting the D17b profile the D2 DIV may exist at > 0.03 in some _**CladeCollection**_ objects and at abundances <0.03 and > 0.005 in all other _**CladeCollection**_ objects. Equally, in the D2 profile the D17b DIV may exist at > 0.03 in some _**CladeCollection**_ objects and at abundances <0.03 and > 0.005 in all other _**CladeCollection**_ objects. See example below.

> 1. Closely related _**AnalysisType**_ objects (those with profiles that only differ by unlocked DIVs) are considered in pairwise comparisons (unlocked DIVs are emboldened below).
> 
> _**AnalysisType**_ D1-D17-D6-**D17b**:
> 
> || D1 | D17 | D6 | D17b | D2 |
> | --- | --- | --- | --- |--- | --- |
> | supporting _**CladeCollection**_ 1 | 0.58 | 0.19 | 0.14 | 0.05 | 0.04 |
> | supporting _**CladeCollection**_ 2 | 0.62 | 0.09 | 0.15 | 0.12 | 0.02 |
> | supporting _**CladeCollection**_ 3 | 0.53 | 0.21 | 0.18 | 0.06 | 0.02 |
> | supporting _**CladeCollection**_ 4 | 0.68 | 0.16 | 0.11 | 0.03 | 0.02 |
> | supporting _**CladeCollection**_ 5 | 0.55 | 0.18 | 0.13 | 0.12 | 0.02 |
> | supporting _**CladeCollection**_ 6 | 0.54 | 0.18 | 0.21 | 0.06 | 0.01 |
> | supporting _**CladeCollection**_ 7 | 0.68 | 0.12 | 0.16 | 0.04 | 0.00 |
> | supporting _**CladeCollection**_ 8 | 0.55 | 0.18 | 0.24 | 0.03 | 0.00 |
> | supporting _**CladeCollection**_ 9 | 0.54 | 0.15 | 0.28 | 0.03 | 0.00 |
> 
> _**AnalysisType**_ D1-D17-D6-**D2**:
> 
> || D1 | D17 | D6 | D17b | D2 |
> | --- | --- | --- | --- |--- | --- |
> | supporting _**CladeCollection**_ 1 | 0.55 | 0.12 | 0.16 | 0.08 | 0.08 |
> | supporting _**CladeCollection**_ 2 | 0.62 | 0.19 | 0.14 | 0.02 | 0.03 |
> | supporting _**CladeCollection**_ 3 | 0.54 | 0.22 | 0.09 | 0.05 | 0.10 |
> | supporting _**CladeCollection**_ 4 | 0.68 | 0.12 | 0.13 | 0.02 | 0.05 |
> | supporting _**CladeCollection**_ 5 | 0.62 | 0.18 | 0.12 | 0.01 | 0.17 |
> | supporting _**CladeCollection**_ 6 | 0.54 | 0.20 | 0.18 | 0.02 | 0.06 |
> | supporting _**CladeCollection**_ 7 | 0.58 | 0.15 | 0.23 | 0.00 | 0.04 |
> | supporting _**CladeCollection**_ 8 | 0.62 | 0.22 | 0.13 | 0.00 | 0.03 |
> | supporting _**CladeCollection**_ 9 | 0.52 | 0.23 | 0.21 | 0.00 | 0.04 |
> 
> 2. A super profile (D1-D17-D6-D17b-D2 is considered for support with unlocked DIVs are requiring a relative abundance of 0.005. The supporting _**CladeCollection**_ objects with the required abundances of the super type DIVs are emboldened below.
> 
> || D1 | D17 | D6 | D17b | D2 |
> | --- | --- | --- | --- |--- | --- |
> | supporting _**CladeCollection**_ 1a | **0.58** | **0.19** | **0.14** | **0.05** | **0.04** |
> | supporting _**CladeCollection**_ 2a | **0.62** | **0.09** | **0.15** | **0.12** | **0.02** |
> | supporting _**CladeCollection**_ 3a | **0.53** | **0.21** | **0.18** | **0.06** | **0.02** |
> | supporting _**CladeCollection**_ 4a | **0.68** | **0.16** | **0.11** | **0.03** | **0.02** |
> | supporting _**CladeCollection**_ 5a | **0.55** | **0.18** | **0.13** | **0.12** | **0.02** |
> | supporting _**CladeCollection**_ 6a | **0.54** | **0.18** | **0.21** | **0.06** | **0.01** |
> | supporting _**CladeCollection**_ 7a | 0.68 | 0.12 | 0.16 | 0.04 | 0.00 |
> | supporting _**CladeCollection**_ 8a | 0.55 | 0.18 | 0.24 | 0.03 | 0.00 |
> | supporting _**CladeCollection**_ 9a | 0.54 | 0.15 | 0.28 | 0.03 | 0.00 |
> | supporting _**CladeCollection**_ 1b | **0.55** | **0.12** | **0.16** | **0.08** | **0.08** |
> | supporting _**CladeCollection**_ 2b | **0.62** | **0.19** | **0.14** | **0.02** | **0.03** |
> | supporting _**CladeCollection**_ 3b | **0.54** | **0.22** | **0.09** | **0.05** | **0.10** |
> | supporting _**CladeCollection**_ 4b | **0.68** | **0.12** | **0.13** | **0.02** | **0.05** |
> | supporting _**CladeCollection**_ 5b | **0.62** | **0.18** | **0.12** | **0.01** | **0.17** |
> | supporting _**CladeCollection**_ 6b | **0.54** | **0.20** | **0.18** | **0.02** | **0.06** |
> | supporting _**CladeCollection**_ 7b | 0.58 | 0.15 | 0.23 | 0.00 | 0.04 |
> | supporting _**CladeCollection**_ 8b | 0.62 | 0.22 | 0.13 | 0.00 | 0.03 |
> | supporting _**CladeCollection**_ 9b | 0.52 | 0.23 | 0.21 | 0.00 | 0.04 |
> 
> 3. If support is found, a new _**AnalysisType**_ (D1-D17-D6-D17b-D2) is created and the supporting _**CladeCollection**_ objects are associated to this _**AnalysisType**_, and no longer support the _**AnalysisType**_ objects, they were previously associated with.
> 
> 4. Support for the _**AnalysisType**_ objects that were combined to make the super type is reassessed. If sufficient _**CladeCollection**_ objects still support the _**AnalysisType**_ objects in question, the _**AnalysisType**_ remains. Else, if an insufficient number of _**CladeCollection**_ objects are now associated with the _**AnalysisType**_, the _**AnalysisType**_ is deleted. In the example here, both the D1-D17-D6-D17b and the D1-D17-D6-D2 _**AnalysisType**_ objects no longer have sufficient support and so are deleted.
> 
> _**AnalysisType**_ D1-D17-D6-**D17b**:
> 
> || D1 | D17 | D6 | D17b | D2 |
> | --- | --- | --- | --- |--- | --- |
> | supporting _**CladeCollection**_ 7a | 0.68 | 0.12 | 0.16 | 0.04 | 0.00 |
> | supporting _**CladeCollection**_ 8a | 0.55 | 0.18 | 0.24 | 0.03 | 0.00 |
> | supporting _**CladeCollection**_ 9a | 0.54 | 0.15 | 0.28 | 0.03 | 0.00 |
> 
> _**AnalysisType**_ D1-D17-D6-**D2**:
> 
> || D1 | D17 | D6 | D17b | D2 |
> | --- | --- | --- | --- |--- | --- |
> | supporting _**CladeCollection**_ 7b | 0.58 | 0.15 | 0.23 | 0.00 | 0.04 |
> | supporting _**CladeCollection**_ 8b | 0.62 | 0.22 | 0.13 | 0.00 | 0.03 |
> | supporting _**CladeCollection**_ 9b | 0.52 | 0.23 | 0.21 | 0.00 | 0.04 |
> 
> 5. _**CladeCollection**_ objects that are no longer supporting an _**AnalysisType**_ are re-assigned to the closest related existing _**AnalysisType**_ or a new _**AnalysisType**_, whichever best represents the _**CladeCollection**_ objects (DIVs that are found in common and above the 0.03 _withinCladeCutoff_ are emboldened below).
> 
> || **D1** | **D17** | **D6** | D17b | D2 |
> | --- | --- | --- | --- |--- | --- |
> | supporting _**CladeCollection**_ 7a | **0.68** | **0.12** | **0.16** | 0.04 | 0.00 |
> | supporting _**CladeCollection**_ 8a | **0.55** | **0.18** | **0.24** | 0.03 | 0.00 |
> | supporting _**CladeCollection**_ 9a | **0.54** | **0.15** | **0.28** | 0.03 | 0.00 |
> | supporting _**CladeCollection**_ 7b | **0.58** | **0.15** | **0.23** | 0.00 | 0.04 |
> | supporting _**CladeCollection**_ 8b | **0.62** | **0.22** | **0.13** | 0.00 | 0.03 |
> | supporting _**CladeCollection**_ 9b | **0.52** | **0.23** | **0.21** | 0.00 | 0.04 |
> 
> In this instance a new _**AnalysisType**_ is created: D1-D17-D6

Without correction for the effects of the _withinCladeCutoff_, these _**CladeCollection**_ objects will be represented as the two ITS2 type profiles shown above (in the scenario where fewer than 4 of the supporting _**CladeCollection**_ objects contain both the D17b and D2 DIV > 0.03). Again, the _withinCladeCutoff_ is affecting which instances of sequences rather than just which sequences, are being incorporated into an ITS2 type profile and thus creating an artefact. In this scenario, the super-profile of D1-D17-D6-D2-D17b would be a better match. To mitigate this artefact, closely related types are compared in a pairwise manner to see whether their combined _**CladeCollection**_ objects would be better represented by their super-type (combination of DIVs). In this comparison any unlocked DIVs are only required to be found at a relative abundance of 0.005 (0.5%) in the supporting _**CladeCollection**_ objects. If the super-type is found to be a better match, for a subset of the _**CladeCollection**_ objects (>= 4 _**CladeCollection**_ obejcts for support) a new _**AnalysisType**_ is created and _**CladeCollection**_ support is redistributed. If the original _**AnalysisType**_ objects being compared no longer have the required support, due to their supporting _**CladeCollection**_ objects now supporting the new super-type, they are deleted, else, they remain. Any _**CladeCollection**_ object(s) that are not associated with the new super-type, but were associated to one of the original _**AnalysisType**_ objects that no longer has support, are re-associated to an existing or new _**AnalysisType**_ 
Mitigation of _withinCladeCutoff_ artefacts is conducted directly after the ITS2 type discovery phase. The lowering of the lower abundance limits for unlocked DIVs is implemented in ITS2 type profile assignment phase.

back to [Artefact resolutions caused by the _withinCladeCutoff_](#artefact-resolutions-caused-by-the-withincladecutoff) [[top]](#contents)






