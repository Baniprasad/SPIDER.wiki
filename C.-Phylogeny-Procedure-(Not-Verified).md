Here we are learning procedures to build phylogenies of spider clades. 

First, to compare our methods, we built Argiopine phylogeny from gene sequences collected from NCBI. We compare the tree generated with that published (in Cheng & Kunter, 2014) so that we can validate our methodology.

Name of Gene Sequence collected are:-
1. COI=Cytochrome oxidase 1 (mitochondrial)
2. COII=Cytochrome oxidase 2 (mitochondrial)
3. H3A= Histone H3 (nuclear)
4. 28S= 28S rRNA genes (nuclear)

Procedure : -
For building individual gene trees:-
1. The sequence for each gene collected (in .fasta format) separately from NCBI for 63 species(47 in groups and 16 outgroups). The .fasta file is manually created for species which have no sequence data available in NCBI and filled with NNNNN... 
2. Sequences are aligned by Clustal W in MEGA X version 10.0.5 with gap opening/gap extension penalty ratio of 24/8.
3. Alignments for each gene performed independently. Columns for which more than 50-60% data are not available are deleted.
4. Empty box/blocks generated due to alignment are filled with 'N'.
5. The aligned sequence of each gene exported to .fasta format file.
6. These .fasta file converted to .phylip file in online portal(http://phylogeny.lirmm.fr/phylo_cgi/data_converter.cgi)
7. These converted .phylip file used for phylogeny construction in ATGC: PhyML (http://www.atgc-montpellier.fr/phyml/) with bootstrap value of 1000 using 'GTR substitution model'.
8. Trees obtained can be viewed/observed in ATGC: PhyML web portal or SplitsTree software. 
9. Trees can be download in .nwk format to work in R. 

For building a concatenated tree, with all 4 gene sequences concatenated:-
1. All aligned sequence for same species of different genes placed in the same order(in .txt file or .fasta) for all species, and then exported that file to .fasta format. 
2. Then similar steps followed as mentioned above to generate the concatenated tree. 

Questions/Doubts: -
1. Why we are using Clustal W and why gap opening/gap extension penalty ratio is 24/8?
2. Why we are using the 'GTR substitution model' over others?
