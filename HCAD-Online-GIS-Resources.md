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
