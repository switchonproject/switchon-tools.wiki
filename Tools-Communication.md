# Meta-Data Upload Tool API

The Meta-Data Upload Tool accepts the following general **query parameters** for datasets:

* **name**: name of the dataset, mandatory
* **link**: link to the data, mandatory
* **function**: function of the link, optional, default: *download*
 * *download*: direct download, e.g. link points to a zip file
 * *information*: link provides information on downloadable data, e.g. directory listing of multiple files
* **format**: content type of the file (e.g. application/zip), optional, default: *application/octet-stream* (unknown or multiple formats)

The Meta-Data Upload Tool accepts the following extended **query parameters** for datasets that are available through an additional web service:

* **servicetype**: type of the web service, mandatory
 * *WMS*
 * *OPeNDAP*
* **servicename**: name of the service or WMS Layer. If a valid WMS layer name is given, the layer will shown in the BYOD Mapping Component ([Example](http://switchon.cismet.de/sip-snapshot/#/map/object/307))
* **serviceurl**: url of the service. In case of servicetype *WMS*, the URL shall point to the capabilities document.

### Example:
[http://switchon.cismet.de/open-data-registration-snapshot/index.html#?name=OPeNDAP%20TEST%20DATASET&link=http:%2F%2Fdl-ng003.xtr.deltares.nl%2Fthredds%2Fcatalog%2Fthredds%2Fnetcdftest%2Fcatalog.html&function=information&format=text%2Fhtml&servicetype=OPeNDAP&serviceurl=http:%2F%2Fdl-ng003.xtr.deltares.nl%2Fthredds%2FdodsC%2Fthredds%2Fnetcdftest%2Fscanfish_turbidity.nc.html](http://switchon.cismet.de/open-data-registration-snapshot/index.html#?name=OPeNDAP%20TEST%20DATASET&link=http:%2F%2Fdl-ng003.xtr.deltares.nl%2Fthredds%2Fcatalog%2Fthredds%2Fnetcdftest%2Fcatalog.html&function=information&format=text%2Fhtml&servicetype=OPeNDAP&serviceurl=http:%2F%2Fdl-ng003.xtr.deltares.nl%2Fthredds%2FdodsC%2Fthredds%2Fnetcdftest%2Fscanfish_turbidity.nc.html)


# Data Upload Tool API
The Data Upload Tool accepts the following general **query parameters** for datasets:

* **datasetname**: name of the dataset, mandatory
