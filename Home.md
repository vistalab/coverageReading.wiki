This wiki describes Rosemary Le's experimental work and analysis in two papers

* [The field of view available to the cortical reading circuitry, 2017](http://jov.arvojournals.org/article.aspx?articleid=2618824&resultClick=1)
```
The field of view available to the cortical reading circuitry, 2017
Rosemary Le, Nathan Witthoft, Michal Ben-Shachar and Brian Wandell
Journal of Vision, April 2017 Volume 17, Issue 4
```

* Reference 2:  In progress. 

# Software dependencies

* To run the localizers and checkerboards we rely on [vistadisp](https://github.com/vistalab/vistadisp)
* For bars in words we rely on [knkutils](https://github.com/kendrickkay/knkutils)
* For analyses we rely on this repository and [vistasoft](https://github.com/vistalab/vistasoft)

# Experimental Methods

## Localizer methods
### Stimulus set
### Software that controlled the presentation

## Checkerboard pRF methods
### Stimulus set
The stimulus is included in the **vistadisp** repository. 
Make sure this repository is in your Matlab path. 

### Software that controlled the presentation
1. Navigate to coverageReading/retinotopyStimuli/
2. In the Matlab command window, type:

`load paramsForRet_5min.mat`

`params = ret(params)`

The checker retinotopy will then run.

The location of the saved image matrix will be indicated in the params.saveMatrix field. 

## Bars with words, faces, and objects pRF methods
### Stimulus set

**TODO** The image files are large and don't work well with github ... put them somewhere else. 

### Software that controlled the presentation

1.  Go to this page: http://kendrickkay.net/analyzePRF/  and follow steps 1-5 under Stimulus presentation code. 
2.  In the script call_retinotopyKnk.m (located in coverageReading/retinotopyStimuli/) make the necessary edits in the cell "modify here"
3. Run it!

**Other notes**
*  The 'g' button will start the stimulus
*  Once the experiment starts, the 'q' button will let it exit gracefully
*  A params file with all information (stimulus, subject responses) is saved to the same directory where this call_retinotopyKnk.m script is located.

# Analyses

## Scripts (if applicable) corresponding to specific figures in the FOV paper:
These scripts can be found in coverageReading/figures/

**Figure 1**: 
* Screenshots of the experiment
**Figure 2**: 
* Screenshots of the experiment
* figScript_coverage_individual.m



