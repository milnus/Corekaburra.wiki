# Inputs and outputs
This page aims at providing you with nessecary information to format any inputs and understand/handle any outputs from Corekaburra.

## Inputs
Getting you data to a stage where it is compatible with Corekaburra should be solved by by using pan-genome tools like [Panaroo](https://github.com/gtonkinhill/panaroo) or [Roary](https://github.com/sanger-pathogens/Roary). The two main inputs for Corekaburra is a pan-genome folder and a set of genomes used for building the pan-genome. Here is a bit more explaining for each input.

### Genomes
Genomes should follow a '[Prokka](https://github.com/tseemann/prokka)' style gff3 format. Here the ```##FASTA``` flag is given after the annotation part of the gff file.
The genome fasta following the annotations is important for Corekaburra to calculate the distance from core genes to seqeunce breaks.  
Corekaburra will use information on lines in which ```CDS``` is given as the feature (third column) of the input gff files.
Genomes can be inputted as both uncompressed and gzipped files.

### Pan-genome
This is path to the output folder of your pan-genome tool. Corekaburra will then determine what type of tool was used and use the appropriate input file.
Currently only [Panaroo](https://github.com/gtonkinhill/panaroo) and [Roary](https://github.com/sanger-pathogens/Roary) are supported, but in theory an output from any tool can be used, as long as it can be converted into a ```gene_presence_absence.csv``` file in the [format like Roary's](http://sanger-pathogens.github.io/Roary/). 

### Complete genomes
As the gff3 files most of the time does not come with a ```is_circular``` indication in the file, as given [here](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md), if you want some or all genomes to be handles as circular an input file is required.
The input file is a plain text file with each genome on a seperate line as either base filename, full filename or filename with a path (full or relative does not matter).
An example of refernece to complete genomes that Corekaburra can interpret:
```
/path/to/complete_genome_1.gff
/path/complete_genome_2.gff.gz
complete_genome_3.gff.gz
complete_genome_4.gff
complete_genome_5
```

### Core percentage and low_frequency percentage.
## TODO

## Outputs
### core_pair_summary.csv
This file is a go-to file in terms of getting a glance of the results. It contains an overview of all core pairs identified accross the pan-genome. It is reported how often: a pair occurs, each core gene occur, and the core gene co-occur in a genome. Basepairs and accessory genes between core genes in a pair is reported with minimum, maximum, mean and median values. 

This output lets the user quickly sort core pairs by base pairs and accessory genes between core pairs, and is often a good point to start a [down-stream analysis]().

### low_frequency_gene_placement.tsv
A record of all core core in each genome and the pase pairs and accessory genes between them. This file is often too large to manually inspect but is usefull for [querying during analysis]().  

### core_core_accessory_gene_content.tsv
File holding the genome of core pair that have accessory between them. The alast column is giving percent presence category of ```low_frequency``` or ```intermediate_frequeny```. By default the cut-off is at 0.01%, but can be user-defined. Important to note: All core pairs will not appear in this file, only the ones with accessory genes between them. This also means that the same core pair can appear multiple times, if more than one accessory genes is found between a core pair.

### core_segments.csv
Contain the segments of 'stable' core gene pairs identified by Corekaburra. Segments are names by the core genes of each segment end, and each core gene is given an index with segments.

### no_accessory_core_segments.csv
This file is somewhat linked to the ```core_segments.csv```. Segments in this file are sub-segments of the 'stable' segments above, meaning the naming is consistent across the two. Sub-segments are named by core genes at both ends, and given a unique index within their parent 'stable' segment. Each core gene in the sub-segment is also given an index.

### coreless_contig_accessory_gene_content.tsv
This file picks up ant contig that may appear in the genome of the pan-genome, but do not encode any core gene. This could be in the event of a plasmid, not found in large enough numbers of genomes, or a prophage not being assembled. This file could in some cases be of use to identify contigs of potential interest.