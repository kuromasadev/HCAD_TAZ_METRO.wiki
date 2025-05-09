# About the Parcel Viewer 2.0 

The HCAD Parcel Viewer provides the general public and other interested parties basic parcel information.

To locate a parcel, simply click on the map or enter an HCAD account number, address or owner name in the search box and select a parcel from the list.

_Using the Application_
This application offers a map-based view of parcel information that enables supporting agencies, organizations and the general public to locate an area of interest and review common information. It offers a standard overview of property data in a community for real estate professionals and other consumers so they can view this information on all homes as they walk or owner name, view authoritative property characteristics.

![image](https://github.com/user-attachments/assets/a36560c3-6a05-45f6-affa-b23d7e3c1eba)

# About the ESRI Endpoint 

* Directory Services disabled, but still able to use params to request
* Not built to handle a "*" request, as even the web application only loads parcels within the view as the params 
* Maximum viable request limit at a time is 500, and there does seems to be a connection timeout. 
* Records do not have a "last edited by" and seem to summarize real property data

# About the Real Property Data 
* GIS Available separately from the text data
* Real Property Data available for download in bulk based on appraisal years

# About State-managed Assets

![image](https://github.com/user-attachments/assets/b45cc58e-0984-4920-9bfb-76a4f0ce898d)
* Bridges download from TxDOT ESRI GIS Hub, selecting nearby counties, and then performing geospatial filter within METRO Service Area
* Simplified the level of information extracted from the original set, useful data such as current ADT and future ADT, as well as width of sidewalk if present on bridge

![image](https://github.com/user-attachments/assets/e0ec574d-56a8-4f79-b879-b543fa5219d2)
* Rail Road Crossings from FRA, but downloaded via csv, then located and geospatially filtered

# About METRO Assets 
* HGAC maintains in the GIS HUB somewhat recently set of points for Transit Centers, Park and Rides and LRT Stations.
* Not including bus stops in this analysis as local service is highly focused on urban centers in the City of Houston
* Further weight might be assigned if considering the "typical" amount of route connections from any particular parcel, leading towards trip linking theories as it relates to the typical "snapshot"

