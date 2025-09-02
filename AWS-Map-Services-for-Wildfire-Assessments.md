Course link: [Set Up AWS Map Services for Wildfire Assessments](https://bootcampgis.com/product/set-up-aws-map-services-for-wildfire-assessments/)

### Set up EC2 
EC2 instance using Windows 2019 Base Server with FF and Notepad++ installed 

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/9e06ede2-1826-408a-b0c0-5961062ece32" />

### Run a sample site
Sample site running after installing arcgis server and web adaptor (had to manually install a couple of dependencies: .NET Core Hosting Bundle, Microsoft web deploy)

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/9c8ead5d-c767-422a-93c9-d6a040e9efb7" />

### ArcGIS Pro and Python installation
Installed ArcGIS Pro (required installing .NET Desktop Runtime x64; MS Edge Webview2), Anaconda Navigator (required changing EC2 type to R5.large and increasing volume size)

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/b056ea2a-0367-4cde-a349-3fc9e1142b92" />

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/1ef7065c-061c-443f-8c93-6e013928631c" />

### Jupyter notebooks (data science)
Notebooks tried included:

[Fighting California Wildfires](https://developers.arcgis.com/python/latest/samples/fighting-california-forest-fires-using-spatial-analysis/)
m.content.add(fires) > 503 errors (service is unavailable)
Tried and failed on EC2, local Windows, AGOL
[Chennai Floods](https://developers.arcgis.com/python/latest/samples/chennai-floods-analysis-rn/)
Breaks at setting a dict equal to a list (Python version issue?):
ls_water_lyr.extent = area['extent']
[Your First Notebook](https://developers.arcgis.com/python/latest/samples/your-first-notebook/) (after other notebooks failed)
Broken at map1.add_layer(example_item)
ran dir(map1) and then tried
map1.__add__(example_item)
seems to work
[Thomas Fire analysis](https://developers.arcgis.com/python/latest/samples/california-wildfires-2017-thomas-fire-analysis/)
Had to install arcgis-mapping, etc. in navigator
Works more smoothly in Pro
Side_by_side doesn’t completely load (can see “powered by ESRI”, zoom buttons, etc. but no maps) - may be related to OpenGL, etc. 

### ArcGIS Online Management
AGOL groups: private (single-member group only), internal (organization), public.
Preview to the left is of the private group.

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/1278fa7f-f813-4bca-8b74-bb7ba838f8e3" />

### Analysis of historical fire data
Run analysis on historical file data downloaded from USDA using the GUI, then export the Python and run it within the Python window.

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/2a88bdf2-ca33-41ee-85a9-126d932da4e5" />

Running a variation of the above geoprocessing tool as an external Python script from a .bat file. On the left: bat file and Python script. On the right: command line showing results. 
Images below show a script to get a count. Also wrote a script to create a feature class within the gdb. 

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/c7362ab6-1e12-4e71-b30f-31f92da8388f" />

### Configure Windows Scheduler
The .bat file above successfully run from Scheduler:

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/c7056a63-ce36-4806-b939-bc210c818bc6" />

In Pro, imported a feature class into the SDE (spatial database engine) that was set up in SQL Server. Published this feature class from Pro as a service on localhost (Arcgis Server). This required troubleshooting and configuring the Publish Map Service tool to make a copy of, rather than to reference, the feature class in Pro.

Performed troubleshooting for errors produced by an expired ArcGIS Server license. 

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/9f411af3-ebc3-45e5-b106-c7585b2623a7" />

### Set up GitHub for sharing
Created this repository. Downloaded and configured Git Bash on the ec2 instance. Committed a README and the data directory. 

Downloaded a Jupyter notebook from [arcgis-python-api/samples/04_gis_analysts_data_scientists at master · Esri/arcgis-python-api · GitHub](https://github.com/Esri/arcgis-python-api/tree/master/samples/04_gis_analysts_data_scientists) and modified it significantly, both to get the code to work (as much as it can) and to test a Pro workflow.
https://github.com/pmgreen/gisbootcamp/blob/main/notebooks/historical_wildfire_analysis_modified.ipynb

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/ef324648-ff3f-4251-83b9-f1d667a2fdb4" />

https://github.com/pmgreen/gisbootcamp/tree/main/resources (txt)
https://github.com/pmgreen/gisbootcamp/blob/main/notebooks/tennessee_historical_wildfires.ipynb

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/dfdfba9b-a446-456c-97fd-d230fd157ee4" />
