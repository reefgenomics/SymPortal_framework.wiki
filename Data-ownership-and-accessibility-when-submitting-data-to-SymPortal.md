SymPortal is available for researchers to [run locally](https://github.com/didillysquat/SymPortal_framework/wiki/SymPortal-setup) on their own systems. However, to benefit from the additional resolving power of running an ananlysis alongside thousands of other previously-sumbitted samples, researchers are encouraged to submit their data to the remote version of SymPortal hosted at SymPortal.org.

Data submitted by users will most often be unpublished data that is not publicly available. This page aims to address concerns from users about how their data will be used during the SymPortal analysis, and what access will be permitted to their data after it has been submitted to the SymPortal.org database.

It is the aim of the SymPortal team that this page be an evolving reference. As such, if you have any questions or concerns that are not fully addressed here, please get in contact with one of the SymPortal team so that we can add additional information accordingly.

### Submitting data to the SymPortal database and accessibility of data

By submitting data to the remote SymPortal instance hosted on SymPortal.org users agree to have their data loaded into the remote SymPortal database, and have it used as part of SymPortal analyses that are run. This means that their data will be used by the SymPortal analysis to inform on the resolutions of all other samples that are part of the same analysis which their data is a part of.
With respect to users’ unpublished data within the database, the only information that will be accessible to other users is the frequency at which each ITS2 type profile is identified across the database and of course, the information will be anonymised. This is the only information (that is not associated with the user’s own samples), generated from unpublished data, that will be shared with end users.

Should a researcher want to remove their data from the SymPortal framework (whilst it is still unpublished), this is not a problem. 
Users may contact benjamin.hume@kaust.edu.sa.
The data will be removed from the SymPortal database and will therefore not be used as part of any further analyses.
Yes, the user in question’s data will already have informed the resolution of previous analyses but this was part of the initial agreement in submitting their data.

### Use of dataset sequences in the publicly available reference fasta files used to construct blast databases

By submitting their data to the remote instance of SymPortal.org users also agree that sequences from their samples may be added to the publically available reference fasta files.
For most studies, no sequences will be added to the reference fasta files.
In the cases where sequences are added it is usually a very small percentage of the sequences from a dataset and the sequences are completely anonymised (no information regarding which samples or datasets the sequences came from is retained).

### Public accessibility of the remotely hosted SymPortal database

No public access will be given to the SymPortal remote database.
As such, there will be no open database license agreement.
The SymPortal code and all other content in the GitHub repository is provided under the [GNU General Public License v3.0](https://github.com/didillysquat/SymPortal_framework/blob/master/LICENSE.txt).

### Public accessibility of SymPortal resources associated with published work
Once users have successfully published work associated with a SymPortal DataSet or Study
in an academic journal, the associated SymPortal resources
(i.e. DataSet, Study, DataSetSample and ReferenceSequence objects as well as
 meta information such as sample location and taxa), will then be considered
publicly available. Practically speaking, this means that the data associated with these
SymPortal resources will be made publicly available (no login required) 
for viewing and download via the SymPortal DataExplorer at symportal.org.
These resources will also be integrated into results of other users' analyses 
(although this functionality is still in development).

Submission and release of raw sequencing data to a sequence read database,
for example the NCBI Sequence Read Archive, will trigger the same public availability
as publishing in an academic journal.

### User archival of sequencing data to NCBI's Sequencing Read Archive (SRA)
As part of general responsible publishing practices it is expected that users will,
wherever reasonably possible, submit their raw sequencing reads to a properly curated
sequencing archive such as the NCBI SRA, usually with associated meta information via a
BioProject with associated BioSamples.

Importantly, SymPortal is NOT such an archive. Raw sequencing information is NOT stored
in the SymPortal database.

### User data archival of SymPortal results
As part of general responsible publishing practices it is also expected that users will
archive and document the exact SymPortal output set used in a given publication.
This will generally include sequence count tables, between-sample and between-profile
distances, the associated .fasta file and any other resources used.
This is easily achieved at resources such as [Dryad](https://datadryad.org/stash)
or [Zenodo](https://zenodo.org/).
The DOI provided by these resources should be included in the publication.
Doing so will maximise reproducibility of results.

While SymPortal resources associated with publications will be made publicly available
via symportal.org's DataExplorer the results available for a given 
DatSet and DataAnalysis combination may differ from
those used in the publication due to the way in which the SymPortal algorithms
predict ITS2 type profiles. (ITS2 type profiles will change as more sequencing information
is available to the search algorithms)

### Updates of the SymPortal database and analyses

New data analyses are conducted approximately once a week with
 any new submission included at that time.
