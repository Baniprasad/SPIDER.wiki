We are interested in ancestral reconstruction of hunting strategy in spiders at the family level.
For this we need two main things;
1. Family level phylogeny of spiders
2. Character data at the family level

Ancestral character estimation performed in R using packages 'ape', 'geiger', 'phytools'

## Getting phylogeny
We took species level spider phylogeny (write in little detail). 
Total no of taxa present is ,,,,
For all monophyletic family, we pruned all taxa except for one which has approximately in-between branch length (not too long nor too short). That particular taxa represent the family. Then all those taxa renamed with family name.
For non-monophyletic clade, we tried to separate as much as possible then treat the individual groups to a monophyletic clade. In some instances, we clubbed 2 or 3 families and they are represented by one taxon with in-between branch length (see this). In ,,,, instances we clubbed more than 3 families as separating them into individual groups separates family into multiple parts which are not much distance apart. 
There are few cases in which specific families separate by a large no of taxa, in that case we represent them as part1, part2, etc (see this).
.... No of species are pruned from original phylogeny (......) as they are pruned in best .........
All the taxa renamed with a family name (in case of multiple families represented by one taxon they are represented by combination of family  see this...family a+family b+..).
Resultant phylogeny is here(...)
Total no of taxa present
Ingroup = 
Outgroup = 

Phylogeny is converted into .tree format in R.
Then it is converted to a ultrametric phylogeny using 'force.ultrametric' function with 'extend' method.
## Getting character data
After going through literature, books, and field guides we compile a family level character data with reference, which can be found here....... 
We classify character data into SW (Sit and Wait), Active, and in-between. 
For a family to be categorized under Sit and Wait (SW), most species should sit in their burrows or webs and wait for their prey to fall in their trap.
For Active hunter, most of the species search for their prey. For in-between some species within a family are SW and some are Active hunters.

## Ancestral character reconstruction (for 3 discrete state i.e., SW, Active, and Both)
After getting phylogeny and character data we proceed with ancestral character reconstruction in R.
### Procedure for ancestral reconstruction (with code and results)
Phylogeny imported using 'read.tree' function. Then character data imported with 'read.csv' function.
For ancestral state reconstruction we used 'ace' function. 'ace' only performs ML method of reconstruction for discrete character states. We used 'ER', 'ARD', and 'SYM' model in 'ace' function for reconstruction.
ER or
ARD or 
SYM or 

After getting results we compared different models (ER, ARD, and SYM) using the 'fitDiscrete' function. 
We collected logLikelihood, AIC,...........

From this analysis, we observed ‘ARD’ model shows higher log-likelihood, lower aicc and higher 'aic.w', so we proceed with ‘ARD’ model.
After that we used 'lambda', 'delta',..................transformation ‘ARD’ model in ML method.
After getting results we inferred that ............ from 'lambda', and ............... from 'delta'. We didn't go for 'kappa' model because ...........

## Ancestral character reconstruction (for polymorphic state)
Here we rename character data as S (for Sit and Wait), A (for Active), and S+A (for both).
Here there is no transition from A to S or S to A. For that transition to take place it must pass through S+A.
For comparision of different model we used fitDiscete function and compare log-likelihood and aic weight. 
‘ARD’ Model shows higher log-likelihood, lower aicc and higher 'aic.w', so we proceed with ‘ARD’ model.


