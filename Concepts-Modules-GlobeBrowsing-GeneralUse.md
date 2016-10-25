# General Use

## Introduction
OpenSpace uses GDAL as the main tool for loading dynamic map datasets for globe rendering. The main source of map datasets we can use within OpenSpace are provided through web map services which lets the user download parts of the datasets from remote servers. There are different variations of web map services used by different providers. The main types are:

* WMS, - Very general and lets the user download any part of a map, heavy for the server
* TMS, - Tiled service, faster than WMS
* TiledWMS, - Tiled service (different interface), faster than WMS
* VirtualEarth

A RenderableGlobe can have six categories of datasets as of the writing of this document, these are:

* ColorTextures,
* GrayscaleOverlays,
* NightTextures,
* WaterMasks,
* Overlays,
* HeightMaps

Each category can have five different map textures per RenderableGlobe and each map texture has a specific Type of “TileProvider”. These types are:

* CachingTileProvider, (default)
* Temporal, (changes the maps depending on the global OpenSpace time)
* SingleImage, (for debugging purpouses)
* ChunkIndex, (for debugging purpouses)
* SizeReference (for debugging purpouses)

The default CachingTileProvider is the one used for most maps and takes a path to a GDAL dataset as input. See example below:

    {
        Name = "ESRI Imagery World 2D",
        FilePath = "map_service_configs/ESRI_Imagery_World_2D.wms",
        Enabled = true,
    }

The FilePath is a path to a file that can be read by GDAL and it has some requirements by OpenSpace.

GDAL can read many different file formats including, but not limited to:

* TIFF, - Geotiffs with information about transforms between longlat space and pixel space
* WMS, - Different types of web map service formats
* VRT - GDAL virtual datasets

The current requirements OpenSpace has on these datasets are that the geo-referenced coordinates are given in longlat space (degrees), as opposed to meters or kilometers, and that the dataset has global coverage of the globe, ie covers the longlat space longitude[-180,180] and latitude[-90,90]

## NASA GIBS WMS Datasets
NASA GIBS provides several datasets accessible through a web map service interface which OpenSpace can read using GDAL. Information about the XML configs for reading these datasets using GDAL can be found on this site: https://wiki.earthdata.nasa.gov/display/GIBS/GIBS+API+for+Developers.
Depending on resolution, number of channels, image formats etc, different settings need to be set in the GDAL WMS config files to read. Information and available datasets can be found on this site:
https://wiki.earthdata.nasa.gov/display/GIBS/GIBS+Available+Imagery+Products.

## Temporal Datasets
A temporal dataset is an extension of GDAL’s WMS dataset definition used by OpenSpace. The dataset features are defined in an XML file just as the WMS files that GDAL reads. An example of an OpenSpaceTemporalGDALDataset is defined below:

Important tags are:
* `<OpenSpaceTemporalGDALDataset>` - Encloses the dataset XML definition
* `<OpenSpaceTimeStart>` -Time in UTC when the first image is to be used (clamps the time)
* `<OpenSpaceTimeEnd>` -Time in UTC when the last image is to be used (clamps the time)
* `<OpenSpaceTimeResolution>` -Temporal resolution of the dataset. E.g. One image per day would be “1d”
* `<OpenSpaceTimeIdFormat>` -Format of the time placeholder ${OpenSpaceTimeId} to be pasted in the URL
* `<GDAL_WMS>` - The GDAL WMS is defined here

The placeholder `${OpenSpaceTimeId}` is replaced with the current Openspace time quantized according to the value provided for `<OpenSpaceTimeResolution>`. Then a new dataset will be loaded and texture images will be updated on the fly.

    <OpenSpaceTemporalGDALDataset>
        <OpenSpaceTimeStart>2015-11-24</OpenSpaceTimeStart>
        <OpenSpaceTimeEnd></OpenSpaceTimeEnd>
        <OpenSpaceTimeResolution>1d</OpenSpaceTimeResolution>
        <OpenSpaceTimeIdFormat>YYYY-MM-DD</OpenSpaceTimeIdFormat>
        <GDAL_WMS>
            <Service name="TMS">
                <ServerUrl>http://map1.vis.earthdata.nasa.gov/wmts-geo/VIIRS_SNPP_CorrectedReflectance_TrueColor/default/${OpenSpaceTimeId}/EPSG4326_250m/${z}/${y}/${x}.jpg</ServerUrl>
            </Service>
            <DataWindow>
                <UpperLeftX>-180.0</UpperLeftX>
                <UpperLeftY>90</UpperLeftY>
                <LowerRightX>396.0</LowerRightX>
                <LowerRightY>-198</LowerRightY>
                <TileLevel>8</TileLevel>
                <TileCountX>2</TileCountX>
                <TileCountY>1</TileCountY>
                <YOrigin>top</YOrigin>
            </DataWindow>
            <Projection>EPSG:4326</Projection>
            <BlockSizeX>512</BlockSizeX>
            <BlockSizeY>512</BlockSizeY>
            <BandsCount>3</BandsCount>
        </GDAL_WMS>
    </OpenSpaceTemporalGDALDataset>

This specific dataset is from NASA GIBS and has daily global coverage from 2015-11-24.

## Local Patches
See [[Build Local DEM Patches to Load With OpenSpace|Concepts/Modules/GlobeBrowsing/BuildLocalDEMPatchestoLoadWithOpenSpace]]