# How to render stars from Gaia DR2 in OpenSpace
_Valid as of July 1, 2018_

This guide will explain how to render stars released by ESA's Gaia mission as their second data release (DR2) without having to create any subsets yourself. 

If you instead want to render your own star data or if you want to create new subsets from the full DR2 then check out [[How to create new subsets and render them (or your own subsets) with OpenSpace | Create/new/subsets/or/render/own/data]] instead.


### 1. Install OpenSpace 

The first step is to download and build a version of OpenSpace that can render the star data. As of June 2018 that is only the `feature/gaia-mission` branch. Hopefully it will be merged into master soon enough.
For help with building OpenSpace please see [How to compile OpenSpace](https://github.com/OpenSpace/OpenSpace/wiki/General-Getting-Started-Guide-Compiling-OpenSpace).


### 2. Define which scene to run

OpenSpace has several different scenes depending on what you want to show. To change scene open `OpenSpace/openspace.cfg` and make sure that `Asset = "gaia_mission"` is set. The Gaia feature will be included into the default scene soon enough but as of June 2018 it has not.

To change anything in the scene go to `OpenSpace/data/assets/gaia_mission.scene`. By default the full Digital Universe catalog will be loaded in addition to the Gaia stars as well as the Sun, Earth, Moon and a model of the Gaia spacecraft.


### 3. Define what dataset to render

In `OpenSpace/data/assets/scene/milkyway/gaia/gaiamission.asset` the user can define what dataset to render. 
By default the radial velocity dataset of 7.2 million stars will be downloaded and rendered on startup. 
The size of the dataset is 335 MB and it will be stored in the sync folder within the OpenSpace directory.

An additional dataset of 618 million stars is available for download as well. It can be downloaded by using the _TaskRunner.exe_ with "gaia_download.task". The dataset consists of all stars with a parallax error below 0.5 and is about 28 GB in size. 

The same script will also download the full DR2 dataset with 24 binary values per star. This dataset is 151 GB in size and can be used to create new subsets (as explained in [[How to create new subsets with OpenSpace | Create/new/subsets/or/render/own/data]]). If that is not interesting at the moment then go to `OpenSpace/data/assets/scene/milkyway/gaia/gaia_dr2_download_stars.asset` and comment out the lines regarding "Gaia DR2 Full Raw".

To change dataset use to "localStars" variable in `gaiamission.asset`to point to another directory. 
Loading from disk will be much faster if using a SSD hard drive so if that is available please consider moving the dataset from `OpenSpace/sync/http/gaia_stars_rv_octree/1/` to a directory named `/DR2_rv_Octree[10kSPN,20dist]/`on the SSD drive and change the "localStars" variable accordingly.

### 4. Running OpenSpace

When running OpenSpace there are several properties that you can change during runtime. Bring up the menu by pressing the F2 button. The Gaia stars are under `GaiaMission/Gaia Mission/`. For a full explanation of the properties please open `OpenSpace/documentation/Documentation.html#gaiamission_renderablegaiastars`.

The most important aspects are the following: 
* **File Path**

This is used to change dataset during runtime.

* **Render Option**

There are 3 different render modes; _Static_, _Color_ and _Motion_. _Static_ uses only the position of the stars and assume that they all have the same magnitude. _Color_ uses position, absolute magnitude (to calculate luminosity and apparent magnitude) and color. _Motion_ adds velocity to the mix. 
For a realistic rendering use _Color_. To be able to make the stars move use _Motion_.

* **Shader Option**

Sets which technique to use for the rendering. This will change what other options that will are available in the menu. Generally _Points_ are faster than _Billboards_, especially for big datasets, and _SSBOs_ are faster than _VBOs_. _SSBOs_ are not available for Mac users unfortunately. 

* **Thresholds**

Used to filter the data in real-time. Sets min and maximum. If they are set to the same value only that value will be filtered away.

* **Rendered stars**

The number of stars that are actually rendered on screen.

* **Luminosity multiplier**

Used to scale the brightness of the stars. Good to use when traveling further out. 

* **LOD Pixel Threshold**

Turn this up to use LOD data. Not necessary for small datasets (as the RV dataset) but a must for larger ones.

* **Max GPU Memory**

This determines how much memory we can use on the GPUs for our buffers. If nothing is visible and the framerate drops to below 5 fps then try to decrease this value. 
When rendering large datasets and the _GPU Stream Budget_ is down to 0 is may also be a good idea to try to increase this value. Every GPU can allocate different max sizes so it is a matter of trial and error for every new hardware. When you have found the maximum for you computer you can store that value in `gaiamission.asset` so it will be used on startup the next time.


For _Points_ you then have **Filter Size** and **Normal Distribution Sigma** that determines the size and form of the stars. A bigger filter size will decrease the performance. 

For _Billboards_ you instead have the **Billboard Size** and **Close-up Boost Distance** for changing the size. A larger size will decrease the performance here as well.
