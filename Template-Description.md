# General
* All templates are comma separated (CSV) and all fields are quoted using double quotes (")
* There are currently three templates - **samples**, **mixs**, and **full** (combination of the previous two). The samples template refers to general information about the samples (title, taxonomy, sequencing procedure), while the **mixs** template refers to metadata according to the [MIxS community standard](http://gensc.org/mixs/).


# Sample
current version: [sample_template.csv](https://github.com/gfbio/molecular-submission-templates/blob/master/sample_template.csv)

field name|mandatory|description
:---|:---|:---
sample_title|**yes**| a unique label for your samples, preferably one you can use to map to any other data (e.g. environmental measurements, experimental conditions)
taxon_id|**yes**|the numeric taxon ID according to NCBI Taxonomy ([search or browse]( [ecological metagenomes](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?mode=Undef&id=410657&lvl=3&keep=1&srchmode=1&unlock)), e.g.  [ecological metagenomes](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?mode=Undef&id=410657&lvl=3&keep=1&srchmode=1&unlock))
sample_description|no|
sequencing_platform|**yes**|The full name of the sequencing machine, e.g. "Illumina MiSeq".  Full list of available values will be provided ASAP.
library_strategy|**yes**| e.g. 'AMPLICON' for community analysis with marker genes like 16S rRNA.  Full list of available values will be provided ASAP.
library_source|**yes**| e.g. "METAGENOMIC" or "METATRANSCRIPTOMIC" for community based analyses. Full list of available values will be provided ASAP.
library_selection|**yes**| e.g for amplicon studies, use ""
library_layout|**yes**| refers to whether the sequence reads are single-end or paired-end (allowed values: "single" or "paired").
forward_read_file_name|**yes**| The complete filename for the forward read as you upload throught the input interface or make available through a file-sharing platform.
forward_read_file_checksum|no| You can calculate the checksum of the read files (e.g. using md5sum on linux) and provide them here. We can use the values to check the integrity of the files after the transfer.
reverse_read_file_name|no| if you have paired-end sequences (*library_layout=paired*); then this field is mandatory
reverse_read_file_checksum|no|You can calculate the checksum of the read files (e.g. using md5sum on linux) and provide them here. We can use the values to check the integrity of the files after the transfer.
checksum_method|no|If your provide a checksum for any of your files, then it is **highly recommended** to provide the method you used (allowed values/methods: "MD5" or "SHA-256")

