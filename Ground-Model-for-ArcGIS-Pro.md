This is the user guide for the [Geocap](https://www.geocap.no) Ground Model Add-In for ArcGIS Pro.

# About Ground Model for ArcGIS Pro
Ground Model for ArcGIS Pro (GM for short) is an Add-In to Esri's ArcGIS Pro. The Add-In and the associated toolbox comes with support for reading, modelling and visualizing data that is used in the geophysical and geotechnical domain.

Some features include:

* Read and visualize seismic SEG-Y files in 2D or 3D.
* Read and visualize log data like LAS and AGS
* View data served by Geocap's Seismic Server, including seismics, wells, horizons
* A built-in 2D/3D viewer specially made to view subsurface data

# Requirements

* ArcGIS Pro 2.7 or later
* A modern PC capable of running 3D graphics as required by ArcGIS Pro. Please consult the official [requirements](https://pro.arcgis.com/en/pro-app/latest/get-started/arcgis-pro-system-requirements.htm) for ArcGIS Pro.

# Acquiring the Ground Model Add-In

Please contact [Geocap](mailto:info@geocap.no) for information on how to get the Ground Model Add-In, or visit the [Geocap web page](https://www.geocap.no)

# Installation

The Ground Model product consists of two components:
*) The ArcGIS Pro Add-In
*) The toolbox, a collection of GP tools.

To  install the Add-In perform one of these actions:
* Double-click on the Add-In file with the `.esriAddInX` and continue with the install
* or
* Place the Add-In file folder that you have assigned as an Add-In folder for Pro. To manage this open ArcGIS Pro and go to _Project -> Add-In Manager -> Options_ and add the directory.

To install the toolbox:
1) Unzip the toolbox.
2) In ArcGIS Pro open the Catalog pane.
3) In the **Toolboxes** item right-click and select **Add Toolbox**.
4) Select the file `Ground Model.pyt` in the unzipped toolbox folder.

To verify the install:
1) Locate the **Geocap** toolbar along the top edge of the application. Click to open.
2) Click **New Geocap Scene** to open a new Geocap viewer window.
3) In the Geocap toolbar click **Add Data** then click **Add data from URL**
4) In the dialog enter the url https://geocap.geodata.no/arcgis/sharing/servers/4a8bb17c1e9e49918be96061e35c5bf5/rest/services/seismicportal/MapServer/6
5) The 3D seismic volume should appear in the Geocap viewer

# Loading Data

In the next section we will look at how to load various data types into the GM module. Generally there are two ways to do this:
1) Load directly from file using one of the GM tools
2) Start by loading into Pro using the conventional Pro methods, then transfer the data to the GM.

We will look at each of these in turn.

## Loading Seismics
The GM supports the reading of SEG-Y 2D files using the tool **SEG-Y Reader**
1) In the ArcGIS Pro Catalog, locate the **Ground Model** toolbox that you installed during the previous steps in this guide
2) Expand the toolbox and double-click the **SEG-Y Reader** tool
3) In the fields:
 * Most SEG-Y files are big-endian and have EBCDIC textual headers. If unsure, leave these to their default values.
 * 


