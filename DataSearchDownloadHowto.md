**Data Search / Download - How to Use**

Observation data are made available via the data search / download page, which provides a variety of interactive data search and download options.  Data may be selected by type, station, date range and world map location.  Selected data may then be downloaded in several different formats for use offline.
 
Data may be downloaded as individual files as submitted to WOUDC where each file is a record of measurements at a particular station and time period.  Multiple file or Bulk data1 access is also available, where all files found as a result of a search can be downloaded at once.  Selections of multiple files can be made by Observation Period (temporal) as well as Location (spatial). The files will be packaged in a .zip format file.
 Note (1): Please note that dataset specific limits are put on bulk data download to maintain quality of service. For larger amounts of bulk data download, please contact us.

**1. Select a Dataset**
The dataset dropdown menu contains downloadable datasets under the following categories: 
•	Total Column Ozone
•	Vertical Ozone Profile
•	UV Irradiance
•	Related Data Centres (Data file URLs only)
 
**2. Select a Station**
Once a dataset is selected, the user can select from a list of associated stations.

**3. Select an Instrument**
Once a station is selected, the user can select from a list of associated instruments. If a station is selected, the instrument selection is based on the station. Otherwise, the instrument list is based on the selected dataset.

**4. Select Observation Period and Station Area**
Users can optionally specify time-based or spatial constraints as part of the search to be provided, allowing for custom search results.

**Observation Period**
There are two ways to adjust the observation period. The graph below automatically updates based on the selection: 
•	Slider: there are two sliders that can be adjusted to dynamically change the Observation Period
•	Manually: start and end dates can be manually entered into the labelled boxes

**Station Area Map**
The map represents the geographic area that will be searched.  This map view can be adjusted as follows: 
•	Panning: click and drag any part of the map
•	Zooming: double-click or using the scroll wheel or by clicking the + or . buttons at the top left of the map.  To return to the full map, click the globe icon on the upper left of the map.  (Note: zooming the map changes the search area immediately.  Only stations within the current map view will be included in the search.)
•	To select an individual station, click the station marker on the map.

**5. Data Distribution**
The graph below the map shows a plot of the total number of observations and the total number of files, limited by the selected observation period and geographic area on the map.  The graph changes immediately with changes to the Observation period, Station or Instrument selections.

**6. Search Results**
After selecting a Dataset and Observation period, clicking the search button will bring up a search results list of datasets. This list can be interacted with in various ways:
•	Show more entries: click on the Show Entries dropdown to change the amount of entries displayed on each page. Additionally, you can cycle through the pages using the arrows or numbers at the bottom
•	Individual raw data files:  Each line of the Search Results corresponds to a data file submitted to WOUDC.   To download any of these files, click on the link in the Observation Date (UTC) column.  You will receive an ExtendedCSV format file exactly as received by WOUDC from the submitter. 
•	Download other formats: to download selected data, click the Download. button at the bottom of the page. After choosing a file format, click on the Download records link to begin downloading
Note (2): Search results of over 10000 records will be delivered via multiple downloads of 10000 records per download. 


**7. Download Formats**
When clicking the Download button, Search results are available in a number of formats produced by WOUDC from submitted data.  Unlike clicking on a single Observation date of the Search results to download a single file, using the Download button combines all of the data in the Search results window into one download.  (Very lengthy Search results may be compressed into several .zip format files to maintain performance.)  The available formats include several ASCII and geospatial formats:
 
Combined observation data
•	Download from database - CSV: Standard Comma Separated Values file. (This is a text file with commas (,) between fields, that is directly readable by spreadsheet applications and other software systems.)  This format combines profile, observation summaries and associated metadata of all the Search results from the WOUDC database. The following table provides an outline of the contents of the CSV, by Dataset type:

Dataset	Download from database                 CSV contents

TotalOzone - monthly observations	       Observation

TotalOzone - daily observations	               Observation Summary

Lidar	                                       Profile Summary

OzoneSonde	                               Profile Summary 
           A header row and one row for each line of results from the       Search Results window.  Each row contains location coordinates, the fields from the Search Results window and a “data block” field which contains an embedded (nested) CSV of the profile data itself.  The embedded CSV of profile data is similar to the submitted profile format and begins with the list of profile elements: “Pressure,O3PartialPressure,Temperature,WindSpeed,WindDirection” etc., followed by the data values, one row per measurement from the sonde.

UmkehrN14 (Level 1.0)	                       Observation
UmkehrN14 (Level 2.0)	                       Observation
Broadband	                               NA
Multiband	                               NA
Spectral	                               Profile Summary
NDACC	                                       NA

Packaged Individual observation files
•	Packaged Extended CSV files in XML wrapper: This is a standard CSV format file with the addition of comments and tags to specify metadata such as station name and location, and different tables within the file.  The data files included are the standard file type for submissions of data to WOUDC (as in 6. above,) but this format combines all of the Search results together and packages them in XML and .zip formats to produce a single file for download.   (While data can be extracted manually from the downloaded file, various XML tools exist to process XML data programmatically.)
•	Data file URLs: a CSV file containing URL references to each of the selected files. This file format does not contain the data itself, but instead contains a list (URL references) of Extended CSV files which contain the actual data.
Geospatial Formats
•	ESRI Shapefile
•	GeoJSON
•	GML2/GML3
•	KML
•	MapInfo File

**Web Accessible Folder (WAF)**
The entire archive of contributed data files in Extended CSV format is made available at http://woudc.org/archive/ for users to browse, download or integrate into their workflows.

**File Transfer Protocol (FTP)**
The archive is also currently available at ftp://ftp.tor.ec.gc.ca/pub/woudc/ for legacy purposes2.
Note (3): The WAF will replace the FTP access which is scheduled to be decommissioned by December 2015. The WAF howto provides examples on how to transition to the WAF.

**Web Services**
In addition to traditional data access mechanisms, WOUDC has made the archive available using geospatial web services adhering to publically available international standards. Web services are systems designed to support machine to machine interaction over a network, and are typically utilized in a client/server computing environment made available through programmatic access, associated tools and applications.
The WOUDC web services adhere to open standards ratified by the Open Geospatial Consortium (OGC), and the International Organization for Standardization (ISO) which enable interoperability and thus make data easy to discover, access, visualize and integrate. OGC and ISO standards play an important role in World Meteorological Organization interoperability as part of the WMO Information System and are supported by numerous off the shelf open source or commercial tools.
The following OGC web services are made available for standards-based, dynamic data access:
•	1. Catalogue Service for the Web (CSW)
•	2. Web Map Service (WMS)
•	3. Web Feature Service (WFS)

1. Catalogue Service for the Web (CSW)
The OGC Catalogue Service provides a common interface to discover, browse and query discovery metadata (data about data). The WOUDC CSW provides a yellow pages catalogue of all WOUDC data available in the archive. Metadata records are formatted using the ISO 19115/19139 geospatial metadata standards.
WOUDC OGC CSW
WOUDC provides OGC CSW (version 2.0.2) at the following endpoint:
http://geo.woudc.org/csw?service=CSW&version=2.0.2&request=GetCapabilities

2. Web Map Service (WMS)
The OGC Web Map Service provides a common interface to visualize geospatial data layers. Typical use of WMS includes simple visualization in web or desktop GIS applications via web friendly image formats such as PNG or JPEG.
WOUDC OGC WMS
WOUDC provides OGC WMS (versions 1.1.1 - 1.3.0) at the following endpoint:
http://geo.woudc.org/ows?service=WMS&version=1.3.0&request=GetCapabilities

3. Web Feature Service (WFS)
The OGC Web Feature Service provides a common interface to access geospatial data. Typical use of WFS includes custom query / raw access to geospatial features. The WOUDC WFS provides archive data in numerous formats, including Extended CSV, KML, CSV, GML, ESRI Shapefile, MapInfo, and GeoJSON.
The WFS has a server side limit of a maximum of 200000 features to ensure quality of service and availability.
WOUDC OGC WFS
WOUDC provides OGC WFS (versions 1.0.0 - 1.1.0) at the following endpoint:
http://geo.woudc.org/ows?service=WFS&version=1.1.0&request=GetCapabilities
Definitions Service
Web Services are modelled and managed using a data taxonomy. An RDF-based definitions service exists to describe WOUDC's data taxonomy and relationships.
WOUDC Definitions Service
WOUDC provides RDF/SKOS at the following endpoint:
http://geo.woudc.org/def
ISO Codelist Catalogue
Codelists are managed using the ISO 19115 standard. An ISO 19115 codelist catalogue exists to describe various WOUDC's domain objects for use in metadata.
WOUDC Codelist Catalogue
WOUDC provides the ISO Codelist Catalogue at the following endpoint:
http://geo.woudc.org/codelists.xml

Examples
The following GitHub examples provide high level access and workflow examples of integrating WOUDC Web Services:
•	pywoudc: High level package providing Pythonic access to WMO WOUDC data services
•	notebooks: A collection of data centre workflows implemented as IPython notebooks 







Data Access  

Table of Contents  
Data Search / Download - How to Use  
1. Select a Dataset  
2. Select a Station  
3. Select an Instrument  
4. Temporal and Spatial Filters  
5. Data Distribution  
6. Search Results  
7. Download Formats  

Access to the WOUDC data archive is available via numerous mechanisms in support of vendor neutral, multi-application access and integration. Whether you are using the website, geospatial tools or custom solutions, the WOUDC data archive provides flexible, authoritative, and near real-time data access.
Every effort has been made to make the WOUDC data archive as accessible as possible. If you have any questions, comments, or suggestions on improving data access, please contact us.
Data Policy
All data and metadata are subject to the WOUDC data policy.
Data Revisions/Updates
The data revision dates are available on the stations list for stations that have provided revised data.
Data Search / Download - How to Use
Observation data are made available via the data search / download page, which provides a variety of interactive data search and download options.  Data may be selected by type, station, date range and world map location.  Selected data may then be downloaded in several different formats for use offline.
 
Data may be downloaded as individual files as submitted to WOUDC where each file is a record of measurements at a particular station and time period.  Multiple file or Bulk data1 access is also available, where all files found as a result of a search can be downloaded at once.  Selections of multiple files can be made by Observation Period (temporal) as well as Location (spatial). The files will be packaged in a .zip format file.
 Note (1): Please note that dataset specific limits are put on bulk data download to maintain quality of service. For larger amounts of bulk data download, please contact us.

1. **Select a Dataset**
The dataset dropdown menu contains downloadable datasets under the following categories:   
•	Total Column Ozone  
•	Vertical Ozone Profile  
•	UV Irradiance  
•	Related Data Centres (Data file URLs only)  
 
2. **Select a Station**
Once a dataset is selected, the user can select from a list of associated stations.
 
3. **Select an Instrument**
Once a station is selected, the user can select from a list of associated instruments. If a station is selected, the instrument selection is based on the station. Otherwise, the instrument list is based on the selected dataset.

4. **Temporal and Spatial Filters**
Users can optionally specify time-based or spatial constraints as part of the search to be provided, allowing for custom search results.

Select Observation Period
There are two ways to adjust the observation period. The graph below automatically updates based on the selection: 
•	Slider: there are two sliders that can be adjusted to dynamically change the Observation Period  
•	Manually: start and end dates can be manually entered into the labelled boxes  

Map  
The view of the map represents the geographic area that will be searched.  The map view can be adjusted as follows:  
•	Panning: click and drag any part of the map  
•	To select an individual station, click on the station marker  
•	Zooming: double-click or using the scroll wheel or by clicking the + or . buttons at the top left of the map. To fully zoom out, click the globe icon on the left. Note: zooming limits the geographical area in which searches take place  

5. **Data Distribution**
The graph below the map shows a plot of the total number of observations and the total number of files, limited by the selected observation period and geographic area on the map.

6. **Search Results**
After selecting a Dataset and Observation period, clicking the search button will bring up a search results list of datasets. This list can be interacted with in various ways:
•	Show more entries: click on the Show Entries dropdown to change the amount of entries displayed on each page. Additionally, you can cycle through the pages using the arrows or numbers at the bottom  
•	Individual raw data files:  Each line of the Search Results corresponds to a data file submitted to WOUDC.   To download any of these files, click on the link in the Observation Date (UTC) column.  You will receive an ExtendedCSV format file exactly as received by WOUDC from the submitter.  
•	Download other formats: to download selected data, click the Download. button at the bottom of the page. After choosing a file format, click on the Download records link to begin downloading
Note (2): Search results of over 10000 records will be delivered via multiple downloads of 10000 records per download.  

7. **Download Formats**  
When clicking the Download button, Search results are available in a number of formats produced by WOUDC from submitted data.  Unlike clicking on a single Observation date of the Search results to download a single file, using the Download button combines all of the data in the Search results window into one download.  (Very lengthy Search results may be compressed into several .zip format files to maintain performance.)  The available formats include several ASCII and geospatial formats: 

Combined observation data  
• Download from database - CSV: Standard Comma Separated Values file. (This is a text file with commas (,) between fields, that is directly readable by spreadsheet applications and other software systems.)  This format combines profile, observation summaries and associated metadata of all the Search results from the WOUDC database. The following table provides an outline of the contents of the CSV, by Dataset type: 

Dataset	Download from database          CSV contents  
TotalOzone - monthly observations	Observation  
TotalOzone - daily observations	        Observation Summary  
Lidar	                                Profile Summary  
OzoneSonde	                        Profile Summary  
UmkehrN14 (Level 1.0)	                Observation  
UmkehrN14 (Level 2.0)	                Observation  
Broadband	                        NA  
Multiband	                        NA  
Spectral	                        Profile Summary  
NDACC	                                NA  

Packaged Individual observation files  
 •	Packaged Extended CSV files in XML wrapper: This is a standard CSV format file with the addition of comments and tags to specify metadata such as station name and location, and different tables within the file.  The data files included are the standard file type for submissions of data to WOUDC (as in 6. above,) but this format combines all of the Search results together and packages them in XML and .zip formats to produce a single download file.   (While data can be extracted manually from the downloaded file, various XML tools exist to process XML data programmatically.)  
 •	Data file URLs: a CSV file containing URL references to each of the selected files. This file format does not contain the data itself, but instead contains a list (URL references) of Extended CSV files which contain the actual data.  
 Geospatial Formats  
 •	ESRI Shapefile  
 •	GeoJSON  
 •	GML2/GML3  
 •	KML  
 •	MapInfo File  

