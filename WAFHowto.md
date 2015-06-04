# The WOUDC WAF

The WOUDC archive is made available via Web Accessible Folder (WAF).  WAF provides a web-based access mechanism to download raw files using your web browser or tools.

The entire archive of contributed data files in Extended CSV format is made available at http://woudc.org/archive for users to browse, download or integrate into their workflows.

Below are examples of working with the WAF using [wget](https://www.gnu.org/software/wget/):

```bash
# download entire archive
wget --recursive --no-parent --reject "index.html*" http://woudc.org/archive/Archive-NewFormat/
# download only Lidar data
wget --recursive --no-parent --reject "index.html*" http://woudc.org/archive/Archive-NewFormat/Lidar_1.0_1/
# download all OzoneSonde data from a specific station
wget --recursive --no-parent --reject "index.html*" http://woudc.org/archive/Archive-NewFormat/OzoneSonde_1.0_1/shp440/
# mirroring mode
wget --recursive --no-parent --reject "index.html*" --mirror http://woudc.org/archive/Archive-NewFormat
# mirroring mode, strip root directory (prevent woudc.org directory creation)
wget --recursive --no-parent --reject "index.html*" --mirror -nH http://woudc.org/archive/Archive-NewFormat
```