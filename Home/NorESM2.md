# Northern Hemisphere

NorESM2 models (NorESM2-LM & NorESM2-MM) show the biggest differences between the available methods (sia_direct and sia_cdo (see [Home](Home) 2. Methods & Priority)).

Running the processing code with the priority set for every ensemble member, therefore, produces large differences between ensemble members (Fig. 1). Since calculating SIA with cdo produces unrealistic values that don’t match the given sea ice concentration (Fig. 2), we decide to delete all NorESM2 cdo runs as they also can’t be downgraded to any other method.

|<img src="uploads/ef60dad473c53401916e599403a690bc/sia_nh_NorESM2-MM_control.png" alt="sia_nh_NorESM2-MM_control" width="500"/>|<img src="uploads/9b4f33ac0e6e655bdf6cc557e24b5ff5/NorESM2-MM_Halo_NH.png" alt="NorESM2-MM_Halo_NH" width="200"/>|
|---|---|
|**Figure 1**: NorESM2-MM Northern Hemisphere September sea ice area. <br> Darker shades show the runs produced with cdo (sia_cdo) and the lighter ones runs from sia_direct.|**Figure 2**: NorESM2-MM sea ice concentration for <br> September 1850 with the two calculated SIAs sia_direct and sia_cdo in the title. <br> CESM2-WACCM-FV2 is used for reference. |

# Southern Hemisphere

In the Southern Hemisphere, even sia_direct shows unrealistic values, especially in the amplitude of the seasonal cycle (Fig. 3). These values do not match their corresponding sea ice concentration (Fig. 4).

|<img src="uploads/a8ac586899f359b0d752f3983c15697d/NorESM2-seasons_1_.png" alt="NorESM_seasons" width="700">|
|---|
|Figure 3: Comparison of sia_direct and sia_cdo for NorESM2-LM and MM in their first two seasons <br> of the first historical ensemble member (r1i1p1f1)|

|<img src="uploads/1c2ecd3c3abf83b38493199bdcf3698c/NorESM2-MM_Halo.png" alt="NorESM2-MM_Halo" width="500"/>|
|---|
|Figure 4: NorESM2-MM sea ice concentration and sea ice area with CESM2-WACCM <br> as a reference model for “correct” SIA.|

Since we do not have any reason to trust sia_cdo for these models due to the behaviour in the Northern Hemisphere, we delete all NorESM2 runs in the Southern Hemisphere for now.