## The output documents

The following documents may be output from SymPortal either as part of a data set submission, an analysis, or a standalone data output:

[**Count tables**](#count-tables)
* sequence count tables (`...DIVs.absolute.txt` and `DIVs.relative.txt`)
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
* .fasta file providing sequence information for the sequences output (`...DIVs.fasta`)
* pre-MED sequence abundance information

### Count tables
#### Sequence count tables
These tables contain information relating to which ITS2 sequences were found in each of the dataset's samples.
Quality control information is also provided within these tables.
They are tab delimited tables generated from exactly the same information but given in terms of absolute and relative counts (denoted as `DIVs.absolute.txt` and `DIVs.relative.txt`, respectively).
The absolute table contains the actual number of sequences returned for each sample.
By contrast, the `DIVs.relative.txt` file details the number of sequences returned from each sample as a proportion of the total number of Symbiodiniaceae sequences (post-quality control, including MED) of that sample.

The first column of the table is the database UID of the sample in question. The sample name is detailed, next followed by 11 quality control parameter results that are:
* _raw_contigs_ - The number of reads after mothurs make.contigs command is run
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

Following the QC reporting columns, the number of sequences that did not have a name associated with them are summated, split by clade.

Finally, the sequences found in samples are listed sorted firstly by clade and then by abundance within the samples output. Samples that do not have a name are designated by their database uid followed by an '_' followed by the clade of the sequence. e.g. 70735_A refers to a sequence from clade A that has a uid of 70735 in the SymPortal database that the sample was loaded to.

#### ITS2 type profile count tables
These tables contain information relating to which ITS2 type profiles were found in each of the dataset's samples. 
It is organised with ITS2 type profiles horizontally and samples vertically. For each ITS2 type profile the following attributes are listed:
* _ITS2 type profile UID_ - The uid of the ITS2 type profile object in the SymPortal database that created the output
* _Clade_ - The clade of the ITS2 type profile object
* _Majority ITS2 sequence_ - A list of the sequences used to define the ITS2 type profile that were as the most abundant sequence in any one of the samples that were found to contain the type.
* _Associated species_ - A list of formal species descriptions that contain ITS2 information that is related to the ITS2 type profile in question. N.B. This does NOT mean that the ITS2 type profile IS representative of these species.
* _ITS2 type abundance local_ - The number of samples in which the ITS2 type profile was found within the set of samples output.
* _ITS2 type abundance DB_ - The number of samples in which the ITS2 type profile was found within the entire SymPortal database from which the analysis was conducted.
* _ITS2 type profile_ - The name of the ITS2 type profile.

In the first column, under the ITS2 type profile meta information is the sample uid.
In the second column the sample name.

At the bottom of the table is the accession number (if available) or SymPortal database uid for each of the sequences used to define the type is given. 
The average abundance of each of the sequence, as well as the standard deviation is also given. 
The references relating to the associated Symbiodiniaceae species is listed. 
Finally, meta information relating to the analysis is detailed.

### Stacked bar plots
The plots for both the sequences and ITS2 type profiles are designed to give a quick overview of the results. 
#### Sequences
If output as part of an analysis, the samples are ordered with those samples containing the most abundant ITS2 type profile being plotted first. If ordered by output as part of loading data into a database, the samples are ordered with those samples containing the most abundant sequences first.
#### ITS2 type profiles
Samples are ordered with those samples containing the most abundant ITS2 type profile being plotted first

### Ordination information
All outputs related to ordination information are clade separated given that sequences from some clades cannot be aligned.

`.dist` files provide pair-wise distances either calculated using a BrayCurtis or UniFrac method.

`.csv` files provide principal coordinate analysis coordinates from the corresponding `.dist` file

`.png` and `.svg` files contain scatter plots of the first two coordinates in the corresponding `.csv` file.

### Further information
#### sequence nucleotide information
a `.fasta` file is output that details the nucleotide sequences for each of the output sequences.

#### pre-MED sequence information
Some researchers may wish to work with sequence information prior to undergoing MED. As such, a pair of `.names` and `.fasta` that contain the sequence information prior to undergoing MED analysis are provided for each sample (these files can be found in the directory that held the original sequence information when performing analyses on a local SymPortal instance. These sequencing files will be provided to researchers who are running their analysis remotely by request).