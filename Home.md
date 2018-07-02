This wiki describes Rosemary Le's experimental work and analysis in two papers

* [The field of view available to the cortical reading circuitry, 2017](http://jov.arvojournals.org/article.aspx?articleid=2618824&resultClick=1)
```
The field of view available to the cortical reading circuitry, 2017
Rosemary Le, Nathan Witthoft, Michal Ben-Shachar and Brian Wandell
Journal of Vision, April 2017 Volume 17, Issue 4
```

* Reference 2:  In progress. 

# Software dependencies

* For the localizer experiment, we rely on [fLoc](https://github.com/VPNL/fLoc)
* For checkerboard retinotopy, we rely on [vistadisp](https://github.com/vistalab/vistadisp)
* For object (words, falsefont, etc) retinotopy, we rely on [knkutils](https://github.com/kendrickkay/knkutils)
* For analyses, we rely on this repository and [vistasoft](https://github.com/vistalab/vistasoft)
* Psychtoolbox is required to display the stimuli as well. 

# Experimental Methods

## Localizer methods

The localizer was modified from Anthony Stigliani's code package. The steps to modify the code are described in this section.

### Stimulus set

**Face stimuli**: adult_grayBackground directory. TODO: store somewhere that is not github

**Word stimuli**:  TODO: store somewhere that is not github

### Software that controlled the presentation

1.  Install the code here: https://github.com/astigliani/fLoc which will set up the directories (data, functions, scripts, and stimuli). Documentation for this code is at: http://vpnl.stanford.edu/fLoc/. 
2.  Go into the **stimuli** directory. Delete all directories except the **scrambled**.
3.  Next we set up the face stimuli: Copy the **adult_grayBackground** directory from _____ and place it at the same level as **scrambled**.
4.  Next we set up the word stimuli: Copy the **hebrew** directory from ____ and put it at the same level as **scrambled**. 
5.  Now we're ready to run. Open the runMe_ScriptLocalizer_tiled.m script.
6.  Edit subject.name in the second cell. 
7.  Run the script. It takes about 30sec for the stimuli to load.

**Other notes**:
* Task: The subject hits a button every time a scrambled image appears. This may occur 0 or 1 time within a word and face block or 4x in a row (when the scrambled images are shown in its own block). The subject performance displayed at the end is incorrect ... never got around to fixing that.

* It is REALLY IMPORTANT that you hit ‘g’ at the end of the run. There will be instructions on the screen that tell you to “hit g to continue" so if you are good at following instructions you should be fine. The order that the categories are displayed (they’re randomized between subjects) will be lost if you forget this step. 

## Checkerboard pRF methods
### Stimulus set
The stimulus is included in the **vistadisp** repository. 
Make sure this repository is in your Matlab path. 

### Software that controlled the presentation
1. Navigate to coverageReading/retAndLocStimuli/
2. In the Matlab command window, type:

`load paramsForRet_5min.mat`

`params = ret(params)`

The checker retinotopy will then run.

The location of the saved image matrix will be indicated in the params.saveMatrix field. 

## Bars with words, faces, and objects pRF methods
### Stimulus set

**TODO** The image files are large and github can't handle them ... put them somewhere else. 

### Software that controlled the presentation

1.  Go to this page: http://kendrickkay.net/analyzePRF/  and follow steps 1-5 under Stimulus presentation code. 
2.  In the script call_retinotopyKnk.m (located in coverageReading/retAndLocStimuli/) make the necessary edits in the cell "modify here"
3. Run it!

**Other notes**
*  The 'g' button will start the stimulus
*  Once the experiment starts, the 'q' button will let it exit gracefully
*  A params file with all information (stimulus, subject responses) is saved to the same directory where this call_retinotopyKnk.m script is located.

# Analyses

## Scripts (if applicable) corresponding to the figures in the FOV paper:
These scripts can be found in coverageReading/figures/

**Figure 1**: 
* Screenshots of the experiment

**Figure 2**: 
* Screenshots of the experiment
* figScript_coverage_individual.m

**Figure 3**:
* A: meshimg_screenShot.m + Photoshop savvy
* B: figScript_coverage_contours_generic_individual.m
* C: figScript_coverage_contours_generic.m

**Figure 4**:
* figScript_coverage_contours_generic_individual

**Figure 5**:
* figScript_coverage_contours_generic

**Figure 6**:
* A: summary_individual_varExp
* B: tSeries_plotVoxelMultipleRms
* C: figScript_coverage_contours_generic

**Figure 7**:
* A: meshimg_screenShot
* B: figScript_coverage_bootstrapOverIndividuals.m +
figScript_coverage_contours_generic +
powerpoint savvy

**Figure 8**:
* A and C: figScript_coverage_contours_generic_individual
* B and D: figScript_coverage_bootstrapOverIndividuals.m +
figScript_coverage_contours_generic +
powerpoint savvy

**Figure 9**:
* figScript_coverage_contours_generic

**Figure 10**:
* B: tSeries_plotVoxeltipleRms
* C: summary_modelPred_vs_testRetest

**Supplementary 1**: VOTRC for each subject
* meshimg_screenShot + Photoshop savvy

**Supplementary 2**: Distribution of pRF parameters
* A: figScript_coverage_contours_generic
* B: summary_roiSurfaceAreas
* C: summary_histogram_allVoxels_multipleSubs_bootstrap

**Supplementary 3**: Right VOTRC FOV, same voxels
* Like Figure 4

**Supplementary 4**: Stimulus dependency, left and right VOTRC FOV — choosing the voxels of those that pass the word or checkerboard threshold 
* Like Figure 5

**Supplementary 5**: Mean map
* Like Figure 5



