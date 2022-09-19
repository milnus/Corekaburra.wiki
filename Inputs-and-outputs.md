# Inputs and outputs
This page aims at providing you with nessecary information to format inputs and understand outputs from Corekaburra.

## Inputs
Getting you data Corekaburra compatible stage should be solved by using [Panaroo](https://github.com/gtonkinhill/panaroo) or [Roary](https://github.com/sanger-pathogens/Roary) to condstruct your pan-genome. The two required inputs for Corekaburra are a pan-genome folder and a set of genomes used to buildit. In the following section you will find a deeper explanation on required and optional inputs.

### Genomes
Genomes should follow a '[Prokka](https://github.com/tseemann/prokka) style' Gff3 format. Here the ```##FASTA``` flag is given after the annotation part of the Gff file. The genome fasta following the annotations is important for Corekaburra to calculate the distance between core genes and seqeunce breaks.  
Corekaburra will use information on lines with ```CDS``` in the feature column (third column) of the input gff files.
Genomes can be inputted as both uncompressed and gzipped files.

### Pan-genome
This is path to the output folder of your pan-genome tool. Corekaburra will then determine what type of tool was used and handle input files appropriately.
Currently only [Panaroo](https://github.com/gtonkinhill/panaroo) and [Roary](https://github.com/sanger-pathogens/Roary) are recognized, but in theory any tools can be used as long as its output can be converted into a ```gene_presence_absence.csv``` file in a [Roary like format](http://sanger-pathogens.github.io/Roary/). To format comply with Corekaburra's expectations of a pan-genome input:  
1. Columns 1, 4, and 5 of the Roary ```gene_presnece_absence.csv``` format must be given in these positions. Remaining columns can be left empty. Column 1 is name of the gene cluster. Column 4 is number of isolates represented in the gene cluster, and column 5 represents number of seqeunces in the gene clsuter. Column 15 and above must represent presence and absence of seqeunces given by ```locus_tag``` of genes present in a cluster, and left blank for absence. Fragmented genes should be concatenated using semicolon (```;```) and all values must be doubble-quoted (```"```).  
2. The Roary like file described above must be named: ```gene_presnece_absence.csv``` and placed in a folder that is given as input to ```-ip```.

### Complete genomes
As Gff3 file do not always come with a ```is_circular``` indication in the file, as exemplified [here](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md), Corekaburra users have to explicitly specify circular/complete genomes. All, none, or some genomes can be given as circular using the ```-cg``` flag.
The input file for ```-cg``` is a plain text file with each genome on a seperate line as either the base filename, full filename or filename with a path (full or relative does not matter).
An example input file that Corekaburra can interpret:
```
/path/to/complete_genome_1.gff
/path/complete_genome_2.gff.gz
complete_genome_3.gff.gz
complete_genome_4.gff
complete_genome_5
```

### Core percentage and low-frequency percentage
Changing the percentage of genomes in which a gene must be present to be called a core gene is often variable from one analysis to another. Due to this Corekaburra allows users to change this parameter with ```-cc``` (core cutoff). This is by default set to 1.0 (100%) presence across all genomes. Presence for core genes is determined by number of genomes multiplied by the core cutoff rounded-down.

A secondary cutoff value ```-lc``` (low cutoff) is given and influences the last column of the ```core_core_accessory_gene_content.tsv``` file. The input to this parameter can not be larger than the core cutoff, and is calculated by number of genomes multiplied by low cutoff value rounded up.

## Outputs
An important thing to note on the output of Corekaburra is the sorting of gene names in a core-pair. The two core genes in a pair is ordered by alphabetical order, if none of the 'genes' are a sequence break. If a seqeunce break is identified as part of a pair, the pair is not sorted. Doing so could result in pairs with the same pair occuring multiple times in the same genome (imagine a core gene being the only one on a contig), making these pairs non-unique in their naming. Therefor be mindfull that seqeunce-break pairs are not sorted and depending on your analysis you can ignore this or sort them yourself after the fact.  

### core_pair_summary.csv
This file is a Go-To file to get a glance of the results. It gives an overview of all core pairs found accross the pan-genome. Reported is how often: a pair occurs, each core gene occur, and the core gene co-occurence. Basepairs and accessory genes between core pairs are reported with minimum, maximum, mean and median values. 

This output lets the user quickly sort core pairs by feature of interest, and is often a good point to start a [down-stream analysis](https://github.com/milnus/Corekaburra/wiki/Down-stream-analyses).

### low_frequency_gene_placement.tsv
A record of all core pairs in each genome and the number of nucleotides and accessory genes between them. This file is often too large to manually inspect but is usefull for [querying during analysis](https://github.com/milnus/Corekaburra/wiki/Down-stream-analyses#querying-outputs).  

### core_core_accessory_gene_content.tsv
File holding the genome of core pair that have accessory between them. The alast column is giving percent presence category of ```low_frequency``` or ```intermediate_frequeny```. By default the cut-off is at 0.01%, but can be user-defined. Important to note: All core pairs will not appear in this file, only the ones with accessory genes between them. This also means that the same core pair can appear multiple times, if more than one accessory genes is found between a core pair.

### Core_gene_grapgh.gml
This is a graph with core genes as nodes and edges symbolising connections between them across genomes. The weight of edges is the number of times two core genes are connectd. This graph can be loaded into Cytoscape the same way as a [pan-genome graph from Panaroo can be](https://gtonkinhill.github.io/panaroo/#/vis/cytoscape). This graph can  be usefull when looking for inversions of genomes within the pan-genome. 

### core_segments.csv
Contain the segments of 'stable' core gene pairs identified by Corekaburra. Segments are names by the core genes of each segment end, and each core gene is given an index with segments.

### no_accessory_core_segments.csv
This file is somewhat linked to the ```core_segments.csv```. Segments in this file are sub-segments of the 'stable' segments above, meaning the naming is consistent across the two. Sub-segments are named by core genes at both ends, and given a unique index within their parent 'stable' segment. Each core gene in the sub-segment is also given an index.

### coreless_contig_accessory_gene_content.tsv
Here any contig that appear in a genome but do not encode any core gene is reported. This could be in the event of a plasmid, not found in large enough numbers of genomes, or a prophage not being assembled. This file could in some cases be of use to identify contigs of potential interest. Each intry is given by the contig name, Gff file name, total accessory genes, and accessory genes split into intermediate- and low-frequency catrogires.