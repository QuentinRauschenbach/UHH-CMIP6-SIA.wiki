# UHH-CMIP6-SIA

> *A short summary of processing CMIP6 sea ice area (SIA) and the decisions made.*
> 
| ![SneakPeak](uploads/f39889f9c2003463bfda9f13113c0ce1/SneakPeak.png) | 
|:--:| 
| *Sneak preview of the first two ensembles of MPI-ESM1-2-LR* |


**Table of Contents**

---

## 1. Experiments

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

---

## 2. Methods & Priority

There are three different ways to get SIA from CMIP6 models:

1. **sia_direct**: SIA provided by the model itself as `siarean` or `siareas`
2. **sia_areacell**: Sea ice concentration (SIC) `siconc` or `siconca` multiplied with a grid-area-file provided by the model as `areacello/a`
3. **sia_cdo**: SIC `siconc/a` multiplied with a grid-area-file calculated via [CDO](https://code.mpimet.mpg.de/projects/cdo/)

SIA is processed in the indicated priority: We first pick sia_direct and if this is not available sia_areacell then sia_cdo.

| ![gridarea_pic_wiki](uploads/91ad373a0a83d9c50996da6fb940a33c/gridarea_pic_wiki.png) | 
|:--:| 
| *by Lena Nicola* |



### 2.1. “Halos”

We find that the three methods do not always produce the same values. For the majority of the models the difference is neglectably small while for others we find differences up to 200% and more.

- *Example plots*
    
    ![Halos.png](UHH-CMIP6-SIA%202f5e9f7dc3a8429aa05db24341e0307d/Halos.png)
    

### 2.2. Special Case 1: Different Methods

Some models do not output the same variables for all runs.
For example, sometimes `siarean/s` is only provided for the first ensemble member or not provided for the piControl run at all. In other cases, the grid `siconc/a` is provided on switches between ensemble members, e.g. from gn to gr1. If the model does not also provide an `areacello/a` file for the ”new" grid, we have to switch from sia_areacell to sia_cdo.

However, we want one consistent method for each model (Southern and Northern Hemisphere treated separately):
In order to achieve this we follow the following procedure:

- If there is only a small minority of ensembles in a different method, we delete those ensembles, but only if this does not cause a whole experiment to get deleted.
- If we cannot use the previous step, we "downgrade" the whole model to the next fully available method. THe list of downgraded models can be found [here](home/Downgraded Models).

### 2.2.1. Special Case 1a: Halo Models with different methods

Some models would suffer from downgrading since the methods are too different. To eliminate unrealistic values we have to delete all the ensembles with a different method even if this causes a whole experiment to be deleted. This had to be done for the two [NorESM2](https://www.notion.so/NorESM2-e5780d2c507c4e5dbe1d3b1f85f226b9?pvs=21) models. 

## 3. Models

[List of Models](list-of-models)
[List of Models](https://www.notion.so/c31ec24a9dfa46ee97ee387e7d701029?pvs=21)

[NorESM2](https://www.notion.so/NorESM2-e5780d2c507c4e5dbe1d3b1f85f226b9?pvs=21)

## 4. Processing Chain & Code

*work in progress*

---

## List of deleted runs

| Model | Scenario | Ensemble | Method | Hemisphere | Notes |
| --- | --- | --- | --- | --- | --- |
| ACCESS-CM2 | ssp585 | r2i1p1f1 | areacell | NH, SH |  |
|  | ssp585 | r3i1p1f1 | areacell | NH, SH |  |
| CESM2-WACCM | ssp585 | r4i1p1f1  | areacell | NH, SH |  |
|  | ssp585 | r5i1p1f1 | areacell | NH, SH |  |
| EC-Earth3-Veg | historical | r12i1p1f1 | cdo | NH, SH |  |
| UKESM1-0-LL | ssp126 | r18i1p1f2 | cdo | NH, SH |  |
| NorESM2-MM | historical | r2i1p1f1 | cdo | NH |  |
|  | historical | r3i1p1f1 | cdo | NH |  |
|  | piControl | r1i1p1f1 | cdo | NH | deletes piControl completely |
|  | ssp245 | r2i1p1f1 | cdo | NH |  |
| NorESM2-LM | piControl | r1i1p1f1 | cdo | NH | deletes piControl completely |
| NorESM2* | all | all | all | SH | see Special Case 1a |

## List of downgraded models

| model | origin method | target method | max error for test file* NH| SH |
| --- | --- | --- | --- | --- |
| ACCESS-ESM1-5 | direct | areacell | 4.375e-04 | 2.034e-03 |
| CESM2 | direct | areacell | 1.969e-06 | 2.236e-06 |
| CIESM | direct | areacell | 6.755e-05 | 1.787e-06 |
| CNRM-CM6-1 | direct | areacell | 3.491e-01 | 1.499e-01 |
| CNRM-CM6-1-HR | direct | areacell | 9.062e-07 | 1.012e-06 |
| CNRM-ESM2-1 | direct | areacell | 3.491e-01 | 1.270e-01 |
| MIROC-ES2L | areacell | cdo | 4.318e-03 | 4.318e-03 |

*first ensemble member of historical