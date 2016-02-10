# Working with WOUDC Web Services

## Overview

WOUDC [Web Services](http://woudc.org/about/data-access.php#web-services) provide machine access to observations via WFS, WMS, and CSW.  These services can be accessed via HTTP.  Services are [CORS](http://enable-cors.org/index.html) enabled.

## Data Download

TODO

## Validation Services

WOUDC Validation Services provide real-time format checking as well as quality assessment for potential data submissions.  Validation services do not ingest data into WOUDC; rather, they are agile and lightweight tools which expose the functionality of WOUDC data processing to support contributors running realtime checks on their data before submitting to WOUDC as a means to improve data quality over time.

Validation Services are realized via the WOUDC Web Processing Service, which provides support for OGC:WPS 1.0.0.  To interact with a WPS, you must submit an XML file as the HTTP request as part of the request/response workflow.  The following validation services exist:

### Process Discovery

To discover WOUDC's process offerings, invoke <http://geo.woudc.org/wps?service=WPS&version=1.0.0&request=GetCapabilities>.  Each `//wps:Process` element represents an advertised process available for use.

### Process Execution

To execute a process, the client must invoke an HTTP POST/XML request.  HTTP POST requests with XML are a bit different then the traditional HTTP POST approach (key=value). An HTTP client opens a connection to the server and sends XML directly. WPS implements HTTP POST in this manner with XML requests.

There are numerous ways to make this type of request, but here are a few:

Python

```python
import requests
requests.post('http://geo.woudc.org/wps', data=open('/path/to/request.xml').read()).text
```

Command line tools:
```bash
# curl
curl -X POST -d @/path/to/request.xml http://geo.woudc.org/wps

# lwp-request
cat /path/to/request.xml | POST http://geo.woudc.org/wps

# wget
wget http://geo.woudc.org/wps --post-file=/path/to/request.xml
```

Let's try running the ExtendedCSV format checkout Process.

Sample XML request:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<wps:Execute service="WPS" version="1.0.0" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0
http://schemas.opengis.net/wps/1.0.0/wpsExecute_request.xsd">
	<ows:Identifier>data-extcsv</ows:Identifier>
	<wps:DataInputs>
		<wps:Input>
			<ows:Identifier>data</ows:Identifier>
			<wps:Data>
				<wps:ComplexData>$RAW_EXTCSV</wps:ComplexData>
			</wps:Data>
		</wps:Input>
	</wps:DataInputs>
</wps:Execute>
```

Notes:
- Save the following file to disk as `foo.xml`
- replace `$RAW_EXTCSV` with an actual ExtendedCSV file (open Extended CSV file in a text editor, select all, copy/paste)
- run the command as per one of the HTTP POST/XML examples, e.g.
 - `wget http://geo.woudc.org/wps --post-file=/path/to/request.xml`
- the response is an XML document with the results of the Process
- TODO: describe outputs on WOUDC website