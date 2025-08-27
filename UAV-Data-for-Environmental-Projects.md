Course link: [Leverage UAV Drone Data for Environmental Projects](https://bootcampgis.com/product/leverage-uav-drone-data-for-environmental-projects/)

### Image Classification
Used Raster to Polygon to then calculate acreage (US Survey Acres). 
Used style by attribute to set symbology.  
50% transparency (with a slider on the far left).  
<img width="65%" alt="image" src="https://github.com/user-attachments/assets/09447d38-94d4-4b69-ab10-72e4d408b6aa" />

### Vernal pool boundaries and ponding extents
Layers are numbered to make the steps a little easier to reconstruct (fill, minus, reclassify, raster to polygon, select by attributes)
To try to find mounds: I used the raster calculator multiplying the original dtm by -1 (based on [this post](https://gis.stackexchange.com/questions/162546/identifying-highs-on-dem-using-arcgis-spatial-analyst#:~:text=Use%20the%20raster%20calculator%20where,absolute%20heights%2C%20not%20local%20maxima.)), then running essentially the same steps but selecting polygons with an area greater than or equal to 150 (pools were selected with area greater than or equal to 300).
<img width="65%" alt="image" src="https://github.com/user-attachments/assets/311e12ac-b608-4b07-a775-1e8684a6ef75" />

### Biodiversity of vernal pools
Created three feature layers and traced vernal pools for each flight, one for each layer
Spatial Join to get Name (vernal pool ID) associated with each polygon
Calculate geometry to find area of each polygon in US Survey Acres
Merge Tool to merge the three layers and find the maximum area 
<img width="65%" alt="image" src="https://github.com/user-attachments/assets/d9d0cd6e-8798-4824-b07e-d6d6babadf0b" />


### Data download and processing
Explored pix4Dmatic while waiting for trial approval for mapper
(Second request for pix4Dmapper trial was granted within a few minutes)
Extra steps needed for Windows11 guest on VBox (which lacks OpenGL 3+)
[Mesa3D](https://fdossena.com/?p=mesa/index.frag) (to emulated OpenGL)
[OpenGL Extensions Viewer](https://realtech-vr.com/admin/glview), per https://support.pix4d.com/hc/en-us/articles/203876689

<img width="65%" alt="image" src="https://github.com/user-attachments/assets/6d589e60-2533-412a-b41b-640a6164f625" />


Lesson 4: Image Acquisition Plan
AOI description: 86 acres, varying terrain with dense (but low) vegetation 
Goal: Quick survey [assumed]
GSP: 10 placed near roads for easy drop off and pickup (ideally not visible by motorists)
Overlaps: 
Frontal: 85%
Side: 70% 
GSD: 10.96 cm/px (used [Propeller’s GSD calculator](https://www.propelleraero.com/ground-sample-distance-calculator/))
Flight height: 400 ft
Capture mode: Single flight following varied terrain elevation 
Flight length: 25 minutes

<img width="30%" alt="image" src="https://github.com/user-attachments/assets/5c703a38-0e0e-4cce-aef1-46e11e80bba6" />
