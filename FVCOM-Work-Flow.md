Welcome to the FVCOM wiki!

## **LIS Coastal LIDAR**

### LIDAR Data:

Here are NOAA links to recent Connecticut LIDAR data and what I've sorted out so far:

2012 Post Sandy Survey: This covers the CT coastline.  A *shp file showing the extent and giving the names of the individual tiles is at: 

ftp://coast.noaa.gov/pub/DigitalCoast/lidar1_z/geoid12b/data/4968/tileindex.zip

The *.las data itself (in *.laz format) is at: ftp://coast.noaa.gov/pub/DigitalCoast/lidar1_z/geoid12b/data/4968/

2014 Post Sandy Survey: This covers river basins and some additional inland areas.  There is a map on page 6 of:

ftp://coast.noaa.gov/pub/DigitalCoast/lidar1_z/geoid12b/data/4968/supplemental/ct2014_usgs_cmgp_sandy_m4968_lidarreport.pdf

The containing folder for this pdf has all the individual *.laz files.  There is also a Google Earth file in the 'supplemental' ftp folder.

The NOAA frontend is at:

  https://coast.noaa.gov/dataregistry/search/collection/info/coastallidar 

There is a viewer at:

  https://coast.noaa.gov/dataviewer/#

using the viewer/ data downloader to generate grids resulted in a raster with numerous coverage gaps, so it is better to download the LAZ files.

There is a gap between the 2012 and 2014 studies, but there are these additional datasets:

2006 FEMA Lidar: Connecticut Coastal (NOTE: could not get Matlab to read these)
2011 FEMA Lidar: Quinnipiac River Watershed (CT)
2011 USGS Lidar: Northeast (NY to ME)

### Parsing LIDAR Data:
LAS files are distributed in a compressed format with extension *.LAZ.  These can be uncomressed to *.LAS files using LASzip which is available at http://www.laszip.org/ .  Both UNIX source and Windows binaries are available and it is quite straightforward

ArcGIS has built in support for reading LAS .  Todd found the following video which describes how to convert these to grids using ArcGIS: 

https://www.youtube.com/watch?v=Ze4j5WV4ZZU

While it is possible that this approach might work on a subsetted data file, ArcGIS remains problematic when dealing with large amounts of data and can fail to display progress bars.  After I finally gave up and wrote some basic code in Matlab, I discovered that parsing the available sets in the Milford area would take over 5,000 hours, so this explains the failure of ArcGIS to process these sets.
