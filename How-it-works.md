# How it works
## Purpose 

The aim of corekaburra is to take information from the pangenome output and process it into a form that can be more readily understood and compared. Typically a pangenome program such as roary will output the following information.

1. whether a gene is "core" or "accessory" based on presence in the genomes
2. the presence or absence of the gene in each genome
3. the order of genes in each genome (relies on locus tags being correctly numbered)

Whilst this information is useful in assessing individual genes it can fall flat when trying to determine 
1. which genes are associated together (such as in mobile genetic elements), 
2. what is the order of the genes in every genome (particularly problematic when refound genes are added with a non sequential locus tag)
3. which core genes consistently contain elements between them (insertion sites)

Corekaburra seeks to address these limitations allowing for a look at the pangenome in the context of shared elements and insertion sites rather than just shared gene content.

## core gene determination
The first step in corekaburra is defining the genes, using a threshold defined by the user. This generally is 100% though can be dropped to account for sporadically missing or truncated genes due to missassembly or biological oddities.

# FIGURE - annotation of the pangenome with core- accessory
# no-annotation  o-o-o-o-o-o-o-o-o-
# core/accessory x-o-o-y-b-a-o-o-o-

## core core pairs
The next step is to look at each genome and determine 
1. the order of the genes (done by referring to the original gff files)
2. which core genes are adjacent in the genome (or abutting a sequence break)
3. what size of accessory content and number of accessory genes are between each core-core pair 

in the above example the core-core pairs determined would have been

sb-X

 x-y

 y-b

 b-a

 a-sb

where sb is sequence break

## accessory content

Once these core-core pairs are determined, once again using the original gff files as our guides we can determine the size of any accessory between the pairs and the number of genes annotated in this accessory segment.

# FIGURE - accessory inserted
# genome 1 x-y-o-o-o-b-a-
# genome 2 x-y-------b-a-

in the above example there are 3 genes inserted in between core-core pair y-b in genome 1. Whilst no genes are inserted in genome 2. 

## looking for inversions

Another type of genomic change that can be difficult to detect in pangenome outputs are genomic rearrangements.

# FIGURE - accessory inserted
# genome 1 x-y-c-a-b-m-n
# genome 2 x-y-m-b-a-c-n

in the above example we have two genomes with core-core pairs differing. core pairs y-c and m-n in genome 1 and y-m and c-n in genome 2. This is indicative of a rearrangment which we can clearly see when comparing the gff files but would be difficult to discern from the pangenome output alone.

## dealing with sequence breaks

## reporting

Once this information is determine