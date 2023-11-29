# UHH-CMIP6-SIA

> *A short summary of processing CMIP6 sea ice area (SIA) and the decisions made.*
> 
| <img src="uploads/f39889f9c2003463bfda9f13113c0ce1/SneakPeak.png" alt="SneakPeak" width="800"  class="center"/> | 
|:--:| 
| *Sneak preview of the first two ensembles of MPI-ESM1-2-LR* |

---

## 1. Experiments & Models

The processing chain covers the following CMIP6 Experiments:

- CMIP
    - historical
    - piControl
- ScenarioMIP
    - SSP1-1.9
    - SSP2-2.6
    - SSP2-4.5
    - SSP3-7.0
    - SSP4-6.0
    - SSP5-8.5

Check out [List of Models](Home/list-of-models) for an overview over all models.

---

## 2. Methods & Priority

There are three different ways to get SIA from CMIP6 models:

1. **sia_direct**: SIA provided by the model itself as `siarean` or `siareas`
2. **sia_areacell**: Sea ice concentration (SIC) `siconc` or `siconca` multiplied with a grid-area-file provided by the model as `areacello/a`
3. **sia_cdo**: SIC `siconc/a` multiplied with a grid-area-file calculated via [CDO](https://code.mpimet.mpg.de/projects/cdo/)

SIA is processed in the indicated priority: We first pick sia_direct and if this is not available sia_areacell then sia_cdo.

| <img src="uploads/60cdc89e220f53dd92e9109a39411909/methods.png" alt="methods" width="500"  class="center"/> | 
|:--:| 
| *Method priority* |


### 2.1. “Halos”

We find that the three methods do not always produce the same values. For the majority of the models the difference is neglectably small while for others we find differences up to 200% and more.

| <img src="uploads/99b253ca725b7e33cb71d7e1dec78214/Halos.png" alt="methods" width="700"  class="center"/> | 
|:--:|
| *Exampled for different "halo" types* |
    

### 2.2. Special Case 1: Different Methods

Some models do not output the same variables for all runs.
For example, sometimes `siarean/s` is only provided for the first ensemble member or not provided for the piControl run at all. In other cases, the grid `siconc/a` is provided on switches between ensemble members, e.g. from gn to gr1. If the model does not also provide an `areacello/a` file for the ”new" grid, we have to switch from sia_areacell to sia_cdo.

However, we want one consistent method for each model (Southern and Northern Hemisphere treated separately):
In order to achieve this we follow the following procedure:

- If there is only a small minority of ensembles in a different method, we delete those ensembles, but only if this does not cause a whole experiment to get deleted. A list of deleted model runs can be found [here](Home/Deleted Runs).
- If we cannot use the previous step, we "downgrade" the whole model to the next fully available method. A list of downgraded models can be found [here](Home/Downgraded Models).

### 2.2.1. Special Case 1a: Halo Models with different methods

Some models would suffer from downgrading since the methods are too different. To eliminate unrealistic values we have to delete all the ensembles with a different method even if this causes a whole experiment to be deleted. This had to be done for the two [NorESM2](Home/NorESM2) models. 


## 3. Processing Chain & Code
The different notebooks in the structure of the processing routine:

![Flowchart-Cr-SIA](uploads/0bbe0ac164a01e548aa5831df8b167fc/Flowchart-Cr-SIA.png)
\ \
\ 
/ 
//
  

Flowchart of the main processing script (Create_SIA_UHH-CMIP6.ipynb):
![Main-Code](uploads/4c0f1d0d704c5525387f03595a43ee3b/Main-Code.png)

---