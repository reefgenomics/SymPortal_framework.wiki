# This page is under development
## The output documents

The following documents may be output from SymPortal either as part of a data set submission, an analysis, or a standalone data output:

[**count tables**]()
* sequence count table (in absolute and relative terms)
* ITS2 type profile count table (in absolute and relative terms)

**stacked bar plots**
* stacked bar plots of sequences in samples (.png and .svg)
* stacked bar plots of ITS2 type profiles in samples (.png and .svg)

**ordination information**
* between sample, clade separated distance matrices (either Bray-Curtis or UniFrac derived)
* between sample, PCoA coordinates
* plots of the first two between sample PCoA coordinates (.png and .svg)
* between ITS2 type profile, clade separated distance matrices (either Bray-Curtis or UniFrac derived)
* between ITS2 type profile, PCoA coordinates
* plots of the first two between ITS2 type profile PCoA coordinates (.png and .svg)

**further information**
* pre-MED sequence abundance information

### Count tables
#### Sequence count tables
Output count tables for the example dataset can be found here (absolute) and here (relative).
The purpose of these tables is to return information on how many of which ITS2 sequences were found in each of the concerned samples.
Quality control information is also provided within these tables.
They are tab delimited tables generated from exactly the same information but in terms of absolute and relative counts (denoted as `.absolute` and `.relative`, respectively).
The absolute table contains the actual number of sequences returned for each sample.
By contrast, the `.relative` file details the number of sequences returned from each sample as a proportion of the total number of Symbiodiniaceae sequences (post-quality control; including MED) of that sample.

The first column of the table is the database UID of the sample in question. The sample name is detailed next followed by 11 quality control parameter results that are:
* _raw_contigs_ - The number of reads after mothurs make.contigs command is run
* _post_qc_absolute_seqs_ - The absolute number of reads remaining after basic mothur-based quality control has been completed (not including size discrimination)
* _post_qc_unique_seqs_ - The unique (distinct) number of reads remaining after basic mothur-based quality control has been completed (not including size discrimination). I.e. the number of lines in the the mothur generated .names file.
* _post_taxa_id_absolute_symbiodinium_seqs_
* _post_taxa_id_unique_symbiodinium_seqs_
* _size_screening_violation_absolute_
* _size_screening_violation_unique_
* _post_taxa_id_absolute_non_symbiodinium_seqs_
* _post_taxa_id_unique_non_symbiodinium_seqs_
* _post_med_absolute_
* _post_med_unique_



