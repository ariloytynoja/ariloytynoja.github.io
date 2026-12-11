
I work on computational analysis of biological data and the development of analysis methods for such purposes. My applied research has focused on population genetics, and mutational mechanisms in DNA replication. My best-known analysis methods are PRANK and PAGAN, programs for phylogeny-aware alignment of multiple sequences, and the publications related to them have been cited over 3,700 times.


### Alignment algorithms

**PRANK** is a probabilistic multiple alignment program for DNA, codon, and amino acid sequences. It’s based on a novel algorithm that treats insertions correctly and avoids over-estimation of the number of deletion events. Instructions for its download and usage are available at the program's [homepage](https://ariloytynoja.github.io/prank-msa). **PAGAN** is a general-purpose method for the alignment of sequence graphs. It is based on the phylogeny-aware progressive alignment algorithm and uses graphs to describe the uncertainty in the presence of characters at certain sequence positions.Instructions for its download and usage are available at the program's [homepage](https://ariloytynoja.github.io/pagan-msa). 

More information about my software and analysis methods can be found in [software publications](/publications#software-and-analysis-methods).

### Applied research

Short-range **template switching** in DNA replication is a mutational mechanism that creates clusters of differences in genomic sequences. I implemented a computational tool for detection of mutation cluster created by template switching and reconstruction of the mutation process ([GitHub](https://github.com/ariloytynoja/fpa)), and have studied their role in the evolution of human genomes ([GitHub](https://github.com/ariloytynoja/short-range-template-switching)). An intriguing property of template-switch mutations (TSMs) is their ability to create perfect reverse-complement repeats with one mutation event. These repeats can form hairpin structures, which are then the basis of all RNA gene secondary structures. We showed that TSMs can explain the evolution of RNA secondary structures through compensatory mutations and create entirely novel microRNA genes. We are currently developing analysis software to identify TSMs in clinical genetics and medical research data.  More information about template switching and RNA gene evolution can be found in [TSM publications](/publications#template-switch-mutations-and-rna-evolution).

I have created analysis pipelines for whole-genome sequencing data and led bioinformatic analyses in various population genetic and comparative genomics projects. The two main study systems have been **pinnipeds** and **stickleback fishes**. In pinnipeds, I have been involved, e.g, in population genetic and comparative genomic studies of Saimaa ringed seals, an endangered population landlocked in a lake ([GitHub](https://github.com/ariloytynoja/saimaa-population-structure)), and the Kangia fjord ringed seals in the Arctic. Our studies on Saimaa ringed seals led them to be recognised as a species of their own ([GitHub](https://github.com/ariloytynoja/pusa_saimensis)). In sticklebacks, I have been especially interested in population genomic processes involved in adaptation and the interplay of genetic divergence through drift and intra- and interspecific gene flow. More information about these topics can be found in [pinniped publications](/publications#pinniped-population-genetics-and-speciation) and [stickleback publications](/publications#stickleback-population-genetics-and-evolutionary-mechanisms).

### Latest research

A sizeable fraction of patients with a genetic disease are left without a diagnosis in genetic analyses. Although less frequent than other mutations, the impact of TSMs is greater than that of SNVs or small indels, and their role in the unresolved patient cases should be verified. 
We have developed professional-level applications, suitable to medical diagnostics, to identify and annotate template switch mutations (TSMs) in genome-scale data. 

<img src="figs/twb.png" alt="TWB" width="900"/>

Twitcher Workbench showing the inferred TSM (1), its genomic context (2) and impact on DNA folding (3).

**The Twitcher tools are available at [https://twitcher.it.helsinki.fi](https://twitcher.it.helsinki.fi).**
