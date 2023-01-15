# Create Plant List
* Plants for the box/trial are identified.
* A randomization function returns the plot locations assigned to each plants.
* A record is recorded for each plant.
## Definitions:
* Plot: is a location in a field for growing plants for a season.  It may also be a pot on a greenhouse bench, or in this case a pot in the grow box.
* Randomization: this assures that plants in different boxes are in different locations.  The statistical randomization minimizes any possible effects that the location (on an edge, next to another type of plant, differences in environment within the box) may have on the phenotype data.
## Questions:
* This may not need to be a page if there is no user intervention.  The issue is around the plants, there is a set of plants that the experiment defines, but it is unclear if a trial picks from this set or they are assigned.  Other than associating the plants with the a trial, the code needs to randomly assign each plant to a particular 'plot' in the box.  If the end user does not pick the seeds, then this can be automated as a step in the trial setup.
* A secondary issue is how many 'plots' there can be for a box, if this is variable or fixed.  I suspect the GBE experiments will be fairly standard, but experiments designed by a school may vary.  There needs to be a mechanism by which the number of plots (and there location in the box) is defined, and to dynamically change the display list accordingly.