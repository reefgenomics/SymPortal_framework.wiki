## The output documents

The following documents may be output from SymPortal either as part of a dataset loading, an analysis, or a standalone data output:

[**Count tables**](#count-tables)
* sequence count tables (`...seqs.absolute.txt` and `seqs.relative.txt`)
* ITS2 type profile count tables (`...profiles.absolute.txt` and `...profiles.relative.txt`)

[**Stacked bar plots**](#stacked-bar-plots)
* stacked bar plots of sequences in samples (.png and .svg; e.g. `...seq_abundance_stacked_bar_plot.png`)
* stacked bar plots of ITS2 type profiles in samples (.png and .svg; e.g. `...type_profile_abundance_stacked_bar_plot.png`)

[**Ordination information**](#ordination-information)
* between sample, clade separated distance matrices (either Bray-Curtis or UniFrac derived)
* between sample, PCoA coordinates
* plots of the first two between sample PCoA coordinates (.png and .svg)
* between ITS2 type profile, clade separated distance matrices (either Bray-Curtis or UniFrac derived)
* between ITS2 type profile, PCoA coordinates
* plots of the first two between ITS2 type profile PCoA coordinates (.png and .svg)

[**Further information**](#further-information)
* .fasta file providing sequence information for the sequences output (`...seqs.fasta`)

### Count tables
#### Sequence count tables
These tables contain information relating to which Symbiodiniaceae ITS2 sequences were found in each of the dataset's samples.
They are ouput at two stages of analysis:
1. After sequence quality control has been completed but before minimum entropy decomposition (MED) has been undertaken (found in the pre-MED directory).
2. After sequence quality control has been completed and after MED has been undertaken (found in the post-MED directory).

For both the pre-MED and post-MED tab delimited tables the same count information is given in terms of absolute and relative counts (denoted as `seqs.absolute.txt` and `seqs.relative.txt`, respectively).
The absolute table contains the actual number of sequences returned for each sample.
By contrast, the `seqs.relative.txt` file details the number of sequences returned from each sample as a proportion of the total number of Symbiodiniaceae sequences of that sample.

Quality control information is grouped in with the post-MED count tables. There are 3 sorts of post-MED count table:

1. `abund_and_meta` containing a combination of the abundance info and the meta info and quality control info for the samples
2. `meta_only` containing only the meta info and quality control info for the samples
3. `abund_only` containing only the abundance info

For the tables that contain meta info, the first column of the table is the database UID of the sample in question. The sample name is detailed, next followed by 11 quality control parameter results that are:
* _raw_contigs_ - The number of reads after mothur's make.contigs command is run
* _post_qc_absolute_seqs_ - The absolute number of reads remaining after basic mothur-based quality control has been completed (not including size discrimination)
* _post_qc_unique_seqs_ - The unique (distinct) number of reads remaining after basic mothur-based quality control has been completed (not including size discrimination). I.e. the number of lines in the the mothur generated .names file.
* _post_taxa_id_absolute_symbiodinium_seqs_ - The absolute number of reads remaining after quality control and taxonomic screening (for Symbiodiniaceae sequences) has been completed.
* _post_taxa_id_unique_symbiodinium_seqs_ - The unique (distinct) number of reads remaining after quality control and taxonomic screening (for Symbiodiniaceae sequences) has been completed.
* _size_screening_violation_absolute_ - The absolute number of reads that were thrown out purely due to size violations (sequences were too long or too short).
* _size_screening_violation_unique_ - The unique (distinct) number of reads that were thrown out purely due to size violations (sequences were too long or too short).
* _post_taxa_id_absolute_non_symbiodinium_seqs_ - The absolute number of reads thrown out during taxonomic screening due to being of a non-Symbiodiniaceae origin.
* _post_taxa_id_unique_non_symbiodinium_seqs_ - The unique (distinct) number of reads thrown out during taxonomic screening due to being of a non-Symbiodiniaceae origin.
* _post_med_absolute_ - The absolute number of sequences deposited into the database having gone through all QC, taxonomic screening and MED analysis.
* _post_med_unique_ - The unique (distinct) number of sequences deposited into the database having gone through all QC, taxonomic screening and MED analysis.

Following the QC reporting columns, the number of sequences that did not have a name associated 
with them are summated, split by clade.
E.g. _noName Clade C_ will contain the total number of sequences from clade C (_Cladocopium_) that did not 
have an alphanumeric name associated to them for the given sample. These 'noName' sequences have 
been given identifiers in the form XXX_\<clade\>.
Do note: the individual abundances of these sequences are given in the count columns of the table.
And, sequences without assigned alphanumeric names may still be used as DIVs in local instances of SymPortal.
In the remote instance of SymPortal, all sequences used as DIVs will have alphanumeric names generated for them
automatically if they are not already named.

Then, the meta info for the samples is reported (as submitted using the data_sheet).

Finally, the sequences found in samples are listed sorted firstly by clade and then by abundance within the samples output.
Samples that do not have a name are designated by their database UID followed by an '_' followed by the clade of the sequence.
E.g. 70735_A refers to a sequence from clade A that has a uid of 70735 in the SymPortal database that the sample was loaded to.

##### Defining intragenomic sequence variants (DIVs) and non-DIV sequences
Not all sequences are DIVs but all DIVs are sequences.
Only sequences that have been used in an ITS2 type profile defininition are DIVs.

**The difference between sequences of the form XXX_\<clade\> and named sequences such as C1** is that
the named sequences have been used as a defining intragenomic sequence variant (DIV) in at least
one ITS2 type profile (from the current dataset being explored or another dataset in the SymPortal remote database).
By contrast, those sequences of the form XXX_\<clade\> have not been used as as a DIV in any ITS2 type profile in the
remote SymPortal database.

**N.B.** Because novel sequences are not named when running the local instance of SymPortal, some sequeneces may still
take the XXX_\<clade\> form, even though they have been used in an ITS2 type profile definition.

#### ITS2 type profile count tables
These tables, similar to the sequence count tables are also provided in both absolute and relative terms.

The tables are also split into: `abund_and_meta`, `meta_only` and `abund_only`.

In the `abund_and_meta`:

These tables contain information relating to which ITS2 type profiles were found in each of the dataset's samples. 
It is organised with ITS2 type profiles horizontally and samples vertically. For each ITS2 type profile the following attributes are listed:
* _ITS2 type profile UID_ - The uid of the ITS2 type profile object in the SymPortal database that created the output
* _Clade_ - The clade of the ITS2 type profile object
* _Majority ITS2 sequence_ - A list of the sequences used to define the ITS2 type profile that were as the most abundant sequence in any one of the samples that were found to contain the type.
* _Associated species_ - A list of formal species descriptions that contain ITS2 information that is related to the ITS2 type profile in question. N.B. This does NOT mean that the ITS2 type profile IS representative of these species.
* _ITS2 profile abundance local_ - The number of samples in which the ITS2 type profile was found within the set of samples output.
* _ITS2 profile abundance DB_ - The number of samples in which the ITS2 type profile was found within the entire SymPortal database from which the analysis was conducted.
* _ITS2 type profile_ - The name of the ITS2 type profile.

In the first column, under the ITS2 type profile meta information is the sample uid.
In the second column the sample name.

At the bottom of the table is the accession number (if available) or SymPortal database uid for each of the sequences used to define the type is given. 
The average abundance of each of the sequence, as well as the standard deviation is also given. 

The references relating to the associated Symbiodiniaceae species is listed in the `additional_info.txt` file as is the meta information relating to the analysis.

**NB** You should not expect the relative abundances of ITS2 type profiles to sum to 1 for a given sample.
In some cases this may be the case, but in general it will not. 
The relative abundance for a given sample-ITS2 type profile
combination is the summed abundances of the sequences 
represented by the DIVs that make up that profile as a proportion of the total number of 
sequences returned in that sample.

For example: If a sample contains only 3 sequences, C1, C2 and C3 of absolute abundances 100, 200 and 200, respectively,
and only 1 profile was predicted for this sample that was C1-C2, then the relative abundance of this ITS2 type profile
would be listed as 0.6 ((100+200)/(100+200+200)). I.e. the 200 C3 sequences were not represented by an ITS2 type 
profile prediction. As such, 0.4 or 40% of the sequences were "unaccounted for" in the ITS2 type profile predictions.

### Stacked bar plots
The plots for both the sequences and ITS2 type profiles are designed to give a quick overview of the results.

Please note that the legends may not contain all sequences or profiles as it is impossible to represent a large number in a single plot. But, all sequences and profiles are plotted.
#### Sequences
If output as part of an analysis, the samples are ordered with those samples containing the most abundant ITS2 type profile being plotted first. If ordered by output as part of loading data into a database, the samples are ordered with those samples containing the most abundant sequences first.
#### ITS2 type profiles
Samples are ordered with those samples containing the most abundant ITS2 type profile being plotted first

### Ordination information
All outputs related to ordination information are clade separated given that sequences from some clades cannot be aligned.

`.dist` files provide pair-wise distances either calculated using a BrayCurtis or UniFrac method.

`.csv` files provide principal coordinate analysis coordinates from the corresponding `.dist` file

`.png` and `.svg` files contain scatter plots of the first two coordinates in the corresponding `.csv` file.

Files containing `_no_sqrt` have not had a square root transformation applied. Those that have
contain `_sqrt`.

### Further information
#### sequence nucleotide information
a `.fasta` file is output that details the nucleotide sequences for each of the output sequences.
