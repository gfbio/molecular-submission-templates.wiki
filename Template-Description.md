# General
* All templates are comma separated (CSV) and all fields are quoted using double quotes (")
* There are currently three templates - **samples**, **mixs**, and **full** (combination of the previous two). The samples template refers to general information about the samples (title, taxonomy, sequencing procedure), while the **mixs** template refers to metadata according to the [MIxS community standard](http://gensc.org/mixs/).
* **IMPORTANT**
   * You can start a submission via GFBio with only the mandatory fields and then we can help you figure out the correct values for the rest.
   * You can add any further columns of relevant data **at the end** of any template.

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
library_selection|**yes**| e.g for amplicon studies, use "PCR"
library_layout|**yes**| refers to whether the sequence reads are single-end or paired-end (allowed values: "single" or "paired").
nominal_length|**yes (conditional)**| A single number denoting the expected insert size. This field is only mandatory for paired-end sequencing (i.e. the value of the **library_layout** column is ''paired''). See https://www.ebi.ac.uk/fg/annotare/help/seq_lib_spec.html) for more information.
forward_read_file_name|**yes**| The complete filename for the forward read as you upload through the input interface or make available through a file-sharing platform.
forward_read_file_checksum|no| You can calculate the checksum of the read files (e.g. using md5sum on linux) and provide them here. We can use the values to check the integrity of the files after the transfer.
reverse_read_file_name|no| if you have paired-end sequences (*library_layout=paired*); then this field is mandatory
reverse_read_file_checksum|no|You can calculate the checksum of the read files (e.g. using md5sum on linux) and provide them here. We can use the values to check the integrity of the files after the transfer.
checksum_method|no|If your provide a checksum for any of your files, then it is **highly recommended** to provide the method you used (allowed values/methods: "MD5" or "SHA-256")

# MIxS
current version: [mixs_template.csv](https://github.com/gfbio/molecular-submission-templates/blob/master/mixs_template.csv)

The fields are not marked as mandatory or optional in the overview table below, because this mixs template consist of a generic, maximum-overlap field list between all environmental packages. This means, depending on the environment your samples originate from, some additional fields might be required. We prefer to handle this on a case-by-case basis for now in order to keep this template small.

field name|description
:---|:---
sample title | the same title as you used in the sample template, so we can match the data. If you use the full template you don't have to repeat this column.
investigation type | refers to the type of material you sequenced, the value is one of: eukaryote,bacteria_archaea,plasmid,virus,organelle,metagenome,mimarks-surve,mimarks-specimen. **Tip**: the correct value for amplicon studies is 'mimarks-survey'.
environmental package | refers to the [MIxS environmental packages](http://gensc.org/mixs/) (e.g. 'water', 'sediment)
collection date | in [ISO8601](https://en.wikipedia.org/wiki/ISO_8601) format, e.g. 2016-01-18
geographic location (latitude) | The latitude in decimal degrees (WGS84).
geographic location (longitude) | The latitude in decimal degrees (WGS84).
geographic location (depth) | depth in meters
geographic location (elevation) | elevation in meters, e.g. if your sample was taken atop a mountain; if you want to express the distance from the surface to the bottom of a water body, use "total depth water column"
total depth water column | E.g. distance from sea surface to the sea floor.
geographic location (country and/or sea) | The country or sea (label from the INSDC list).
environment (biome) | [EnvO](http://www.environmentontology.org) biome term ([browse EnvO biome terms at OLS](https://www.ebi.ac.uk/ols/search?q=biome&ontology=envo))
environment (material) | [EnvO](http://www.environmentontology.org) environmental material term ([browse EnvO material terms at OLS](https://www.ebi.ac.uk/ols/ontologies/envo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FENVO_00010483))
environment (feature) | [EnvO](http://www.environmentontology.org) environmental feature term(s)([browse EnvO feature terms at OLS](https://www.ebi.ac.uk/ols/ontologies/envo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FENVO_00002297))