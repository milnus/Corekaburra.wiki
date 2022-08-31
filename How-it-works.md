# How it works
## Purpose 

The aim of Corekaburra is to take information from a pangenome and process it into a form that can be more readily understood and compared. Typically a pangenome program such as roary will output the following information.

1. Whether a gene is "core" or "accessory" (or other type of group) based on percent presence in the set genomes examined.
2. The presence or absence of genes in each genome.
3. The order of genes in each genome (relies on locus tags being correctly numbered).

Whilst this information is useful in assessing individual genes it can fall flat when trying to determine: 
1. Which genes are associated together and/or in proximity to one another (such as in mobile genetic elements or, operons or loci of accessory genes).
2. What is the order of the genes in every genome (particularly problematic when correcting annotations where non sequential locus tag are added, as is the case for [Panaroo](https://github.com/gtonkinhill/panaroo)).
3. Which core genes consistently contain accessory elements between them (insertion regions).

Corekaburra seeks to address these limitations by integrating core gene synteny, allowing for a look at the pangenome in the context of shared elements and insertion regions rather than just shared gene content.

## Core gene determination
The first step in corekaburra is defining core genes by presence and structure, using a threshold defined by the user. This generally is 100%, though can be dropped to account for sporadically missing or truncated genes due to missassembly, misannotation, or biological oddities.  
For core genes consisting of smaller fragments, all fragments must be neighbouring one another on the same contig, with no other annotations between them. This decission is not perfect, but is the easiest in terms of parsing files and outputs. It will to some extent lower the number of core genes handled by Corekaburra. (If you have an idea of how to handle this problem let us know!)

# FIGURE - annotation of the pangenome with core- accessory
# Co-annotation  o-o-o-o-o-o-o-o-o-
# Core/accessory x-o-o-y-b-a-o-o-o-
![core-gene-figure](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Core_pairs_figure.png)
![Larger_Core_pairs_figure](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Core_pairs_figure_larger.png)
![Core_pairs_figure_even_larger](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Core_pairs_figure_even_larger.png)
![Core_pairs_figure_4](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Core_pairs_figure_4.png)


## Core core pairs
The next step is to look at each genome and determine: 
1. The order of genes (done by referring to the original gff files).
2. Which core genes are adjacent in the genome (or abutting a sequence break).
3. How many base pairs and what number of accessory genes are between each core-core pair. 

In the above example the core-core pairs determined would be:  
sb-a  
 a-b   
 b-c  
 c-d  
 d-sb  

where sb is sequence break/ends of contigs

## Accessory content  
While core-core pairs are determined, we can record the size of any stretch of basepairs and the number of genes annotated in this accessory segment.

# FIGURE - accessory inserted
# genome 1 x-y-o-o-o-b-a-
# genome 2 x-y-------b-a-
![Accessory_inserted](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Accessory_insertion.png)
![Accessory_insertion_larger_larger](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Accessory_insertion_larger.png)

In the above example there are 3 genes inserted in between core-core pair y-b in genome 1. Whilst no genes are inserted in genome 2. 

## Looking for core gene segments

Another type of genomic change that can be difficult to detect in pangenome outputs are genomic rearrangements. Corekaburra allow users to look for these by identifying segments of core genes that are 'stable' across genomes. A segments is ≥2 core genes that are found to pair in all possible genomes where they co-occur.  
to identify segments Corekaburra:  

1.  Builds a graph with core genes as nodes and edges between nodes weighted by the number of times core genes are found in a pair together.  
2.  Identifies all core genes that are connected to >2 other core genes (not counting seqeunce breaks) across all genomes (multi connected genes)
3.  Searches all paths between multi connected genes that does not hold a third multi connected gene. (segment)

These segments are 'stable' (not broken by rearrangements or genes that move to other parts of the genome) and can therefor be used to examine rearrangements.  

Corekaburra also identifies another type of segment (sub-segments), which are segments not interupted by insertion of accessory genes.
These are simply found by passing the 'stable' core segments and making sure no accessory genes are inserted between core pairs across all genomes.  

# FIGURE - Segment search
# genome 1 x-y-c-a---b-m-n-o
# genome 2 x-y-m-b---a-c-n-o
# genome 3 x-y-c-a-i-b-m-n-o
![Stable_core_segment_search](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Stable_core_segment_search.png)
![Stable_core_segment_search_larger](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Stable_core_segment_search_larger.png)


In the above example we have three genomes with two core genes having ≥3 core gene neighbours. Core gene _y_ neighbours _x_, _c_, and _m_ and core gene _n_ neighbours _m_, _c_ and _o_. When searching for 'stable' core segments in the three genomes Corekaburra would identify: _x_-_y_, _c_-_a_-_b_-_m_, and _n_-_o_ as segments. When looking for sub-segments _c_-_a_-_b_-_m_ would be divided into _c_-_a_ and _b_-_m_, due to the presence of the accessory gene _i_ between _a_ and _b_ in _genome 3_.

Changes in core pairs like y-c and m-n in genome 1 and y-m and c-n in genome 2 are indicative of a rearrangment. These can clearly be seen when comparing a handfull of genomes or the gff files but would be difficult to discern from the pangenome output alone, without core gene synteny. 

## dealing with sequence breaks
Until every genome we sequence is a 'closed/complete' genome we have to deal with 'incomplete/broken' genomes. This results in some core genes being next to sequence breaks. When this happens, Corekaburra will report this. It will, as with of core core pairs, report the number of basepairs and potential accessory genes until the break occurs.

This information can be usefull in some cases, where seqeunce breaks are induced by specific events, such as insertion of mobile genetic elements. In the example figure genome 1 carries no propahge and assembles nicely. Genome 2 carries a prophage between core gene _b_ and _c_. In genome 3 _b_ neighbours a seqeunce break, but in between _b_ and the break is acccessory gene _P_ indicating a potential insertion of some mobile genetic element, and with knowledge of genome 2 we could suspect it being a prophage of sorts. Out suspicion is increase by the presence of _E_ in the region between the seqeunce break and _c_.

# FIGURE - Sequence break's usefullness
# genome 1 a-b-c-d
# genome 2 a-b-P-H-A-G-E-c-d
# genome 3 a-b-P-     -E-c-d
![Seqeunce_break_use](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Seqeunce_break_use.png)
![Seqeunce_break_use_larger](https://github.com/milnus/Corekaburra/wiki/Wiki_figures/Seqeunce_break_use_larger.png)


One thing to note about seqeunce break and their reporting is the ordering of the pair the include a sequence break. Normally names of core genes in a pair are sorted to construct the name of the pair. This is not the case for seqeunce breaks. This makes it so that a core gene, _X_ can be in pairs named seqeunce_break-_X_ and _X_-seqeunce_break. This does not mean that these pairs are different, but only that _X_ was found to be one either one end or the other in seperate genomes. 
This decision makes it so that you can not have the 'same' core-pair twice in a genome, in the event of a single core gene on a conting, which would result in two pairs with the same name (sequence_break-_X_) in the same genome. 

## reporting and outputs
For a full description of output files see [the section](https://github.com/milnus/Corekaburra/wiki/Inputs-and-outputs#outputs) on this.
