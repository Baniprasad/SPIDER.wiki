We are interested in ancestral reconstruction of hunting strategy in spiders at the family level.
For this we need two main things;
1. Family level phylogeny of spiders
2. Character data at the family level

Ancestral character estimation performed in R using packages 'ape', 'geiger', 'phytools'

## Getting phylogeny
We took species level spider phylogeny ([raw_phylogeny](https://drive.google.com/file/d/1TGG7hCckExZMUMadQphegFTD9bf5WdtH/view?usp=sharing)) from Wheeler et al, 2016. Total no of taxa present is 969.
For all monophyletic families, we pruned all taxa except for one which has approximately in-between branch length (not too long nor too short). That particular taxa represent the family. Then all those taxa renamed with family name.
For non-monophyletic clade, we tried to separate as much as possible then treat the individual groups to a monophyletic clade. In some instances, we clubbed 2 families (or part) and they are represented by one taxon with in-between branch length. In 2 instances we clubbed 3 or more than 3  families as separating them into individual groups separates family into multiple parts that are not much distance apart. 
There are few cases in which specific families separate by a large no of taxa, in that case, we represent them as part1, part2, etc (eg. Austrochilidae-part1, Austrochilidae-part2).
All the taxa renamed with a family name (in case of multiple families represented by one taxon they are represented by combination of families (eg. "Nemesiidae+Microstigmatidae+Cyrtaucheniidae(part2)").
Resultant phylogeny is [here](https://drive.google.com/file/d/1C2d48uL9_gEvxYRJ79DPctGyC0Hsk3W1/view?usp=sharing).

Total no of taxa present = 125 (Ingroup = 118 (it does not refer to 118 spider families as 2 individual taxa can have same family with part1 and part2, and in some case one taxon can represent multiple families or parts of families), Outgroup = 7).
Phylogeny is converted into .tree format in R.

## Getting character data
After going through the literature, books, and field guides we compile family level character data, which can be found [here](https://docs.google.com/spreadsheets/d/1zKwYy2ahH8krlv3wipxssD6W-pUGPq4LFH-YeCRShFY/edit?usp=sharing).
We classify character data into SW (Sit and Wait), Active, and in-between. 
For a family to be categorized under Sit and Wait (SW), most species should sit in their burrows or webs and wait for their prey to fall in their trap.
For Active hunters, most of the species search for their prey. For in-between some species within a family are SW and some are Active hunters.

## Ancestral character state reconstruction 
From family-level phylogeny, all outgroups and 2 ingroups ("Megadictynidae" and "Penestomidae") are removed as we didn't have much information about their hunting strategy at the family level.
Then it is converted to an ultrametric phylogeny using 'force.ultrametric' function with the 'extend' method.
After getting phylogeny and character data we proceed with ancestral character reconstruction in R.

### Procedure for ancestral reconstruction for 3 discrete state i.e., SW, Active, and Both (using 'ace' function)
Phylogeny imported using 'read.tree' function. Then character data imported with 'read.csv' function.
For ancestral state reconstruction we used 'ace' function. 'ace' only performs ML method of reconstruction for discrete character states. We used 'ER', 'ARD', and 'SYM' model in 'ace' function for reconstruction.
ER or equal rates model offers 1-parameter.
SYM or symmetric model offers 2-parameters, forward, and reverse transition between states are equal.
ARD or all rates different offers multiple parameters, all transitions may have different values. 

After getting results we compared different models (ER, ARD, and SYM) using the 'fitDiscrete' function based on log-Likelihood, AICC. 
From this analysis, we observed ‘ARD’ model shows higher log-likelihood, lower AICC, and higher 'aic.w', so we proceed with the ‘ARD’ model.
After that, we used 'lambda' and 'delta' transform on ‘ARD’ model in the ML method.
We got lambda value 1. So we infer that hunting strategy posses a strong phylogenetic signal, spiders with similar hunting strategies are related.
We got delta ~0.3. From this, we infer that recent evolution has been relatively slow in case of hunting strategy in spiders.

### Procedure for ancestral reconstruction for polymorphic state (using 'fitpolyMk' function)
Here we rename character data as S (for Sit and Wait), A (for Active), and S+A (for both).
Here there is no transition from A to S or S to A. For that transition to take place it must pass through S+A.
For comparison of different models, we used 'fitDiscete' function and compare log-likelihood and AICC. 
‘ARD’ Model shows higher log-likelihood, lower AICC and higher 'aic.w', so we proceed with the ‘ARD’ model.

## Ancestral character state reconstruction with 'ARD' model (ML method) using 'ace' function with
### ignoring all tips which represent more than 1 family (here #8)
From 'spider_phylo_ag.tree', all taxa with more than 1 family pruned and the resulting phylogeny is [here](error).
Same taxa also removed from the character file and ancestral character state reconstruction performed using 'ace' function for 'ARD' model.
Then applied 'lambda' and 'delta' transform using 'fitDiscrete' function to check the phylogenetic signal.
### ignoring all tips with 'both' character (here #8)
From 'spider_phylo_ag.tree', all taxa with character value 'both' pruned and the resulting phylogeny is [here](error).
Same taxa also removed from the character file and ancestral character state reconstruction performed using 'ace' function for 'ARD' model.
Then applied 'lambda' and 'delta' transform using 'fitDiscrete' function to check the phylogenetic signal.