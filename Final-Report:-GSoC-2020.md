# Enhancing ARScale and CloudAnchor support to the MapMint4ME Android Application

<p align="left">
<img src="https://github.com/omshinde/MapMint4ME/blob/gsoc-2017-camera/examples/images/MapMInt4ME_logo.jpg" width="50" height="50">
</p>

## Google Summer of Code 2020

* Author   - [Aditi Sawant](https://wiki.osgeo.org/wiki/User:Aditi_Sawant)
* Mentor 1 - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 2 - [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde)
* Organization - [OSGeo](http://www.osgeo.org/), [MapMint](http://mapmint.com/)
* Developer Community - [The ZOO Project](http://www.zoo-project.org/)

### Abstract
MapMint is an internet-based **Geographic Information System** (GIS), which is designed to facilitate deployment of **Spatial Data Infrastructure** (SDI). In an SDI, geographic data, metadata, tools, and the users are connected in an interactive manner in a framework so as to use the spatial information in an efficient and flexible way.
MapMint combines various different software in a complete and coherent web mapping platform, thus helping users in building their own maps and web-applications. These web-services are built on top of the [ZOO-Project](http://zoo-project.org/). The ZOO-Project, at the heart of MapMint, is capable of deploying WPS data processing services, efficiently and easily. For this, it uses [MapServer](http://mapserver.org/) as the [Open Geospatial Consortium](http://www.opengeospatial.org/ogc) (OGC) services engine. MapServer provides the following functionalities:
* [Web Map Service](http://www.opengeospatial.org/standards/wms) - Visualization and Analysis of geographical data
* [Web Coverage Service](http://www.opengeospatial.org/standards/wcs) - Accessing Image data
* [Web Feature Service](http://www.opengeospatial.org/standards/wfs) - Accessing geographic data in vector format

MapMint services provide a user-friendly interface to interact with these web services, ranging from a simple map display to complex geographical operations. MapMint4ME is an Android application for field data collection used for [MapMint](http://mapmint.com/) web-services.

The aim of the project is to extend Augmented Reality (AR) support in the MapMint4ME application. The motivation for the project was to improve field data collection. AR Simulation module will help users to visualize 3D objects simulation in real world scenes. AR Area module will help users to export measured AR measurements into text format and that will be used for further analysis. MapMint4ME works without the internet too, so adding a GPS Satellite information module will increase the information gathering process very efficiently.   

### MapMint4ME before GSoC 2020:
MapMint4ME is an android application with the capability to record data on the field to take photos, record their position, and view their current location on a map based on the configuration settings of their MapMint server. When the user returns to a place with access to the internet, the recorded data can be uploaded back to the MapMint server. MapMint4ME is also able to store media files and able to receive data directly from sensors.
In GSoC 2019, Augmented Reality support added in MapMint4ME. Under Augmented Reality stream mainly three different features were added to the MapMint4ME using Google ARCore. They are mainly Cloud Anchors, AR Drawing and AR Scale.

### Updates in MapMint4ME during GSoC 2020:

Augmented Reality support extended in MapMint4ME. Following three different features were added to the MapMint4ME using Google ARCore. The added features are as follows:

<img src="https://github.com/aditis1204/MapMint4ME/blob/ARArea/examples/Final%20(1).jpg" width="800" height="600">

* **AR Simulation** : A simulation is an approximate imitation of the operation of a process or system. Augmented Reality simulation serve purpose of experimentation and usability evaluation. In this module, user can placed any 3D object in real world scene virtually. User can virtually able to adjust object's position and adjust its size according to its need. Simulation 3D object module also involves accelerating which involves mainly left, right and forward direction movements. this 3D object in real world domain. Added functionality for rotating this 3D object. 

* **AR Area**: Measuring real world things with the help of augmented reality is objective of this task. User can able to measure length, width and height for multiple objects and save all those measurements in text format. Later after taking all measurements user can export those option and easily able to save in google drive or internally as text file.

* **GPS Satellite Module**: As MapMint4ME works without internet also, So for offline data collection GPS Coordinate plays an important role. Apart from GPS Coordinates, GPS Satellite information is also necessary. GPS Satellite information module provides following information for each detected satellite using [GpsSatellite Class](https://developer.android.com/reference/android/location/GpsSatellite) in Android.   

      1) PRN No  : Psuedo Random No for satellite

      2) SNR : Signal to noise ratio for satellite

      3) Azimuth: Azimuth angle for satellite

      4) Elevation : Elevation angle for satllite

      5) UsedInFix: Boolean value representing if satellite used to fix location or not

     This module also shows how many satellite detected and out of which how many actually used to fix GPS Coordinates. 

 

