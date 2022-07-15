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


## Outputs
### core_pair_summary.csv
### low_frequency_gene_placement.tsv
### core_core_accessory_gene_content.tsv
### core_segments.csv
### no_accessory_core_segments.csv