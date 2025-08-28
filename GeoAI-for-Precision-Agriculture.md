Course link: [Develop GeoAI Models for Precision Agriculture](https://bootcampgis.com/product/develop-geoai-models-for-precision-agriculture/)

### First Geo AI Model
Steps:
* Logged into USGS Earth Explore
* used NAIP (orthoimagery was not available for rural area of interest) 
* Downloaded the [ESRI pre-trained tree detection model](https://doc.arcgis.com/en/pretrained-models/latest/imagery/introduction-to-tree-detection.htm)
* Downloaded the [ESRI deep learning framework](https://github.com/Esri/deep-learning-frameworks) for ArcGIS Pro 3.4
* Ensured  (via Package Manager) that the Python environment in Pro was set to the standard one (arcgispro-py3)
* Discovery: Pointing to a cloned environment produced errors because the deep learning frameworks are automatically installed into the standard one by the Windows installer
* Ran the Detect Objects Using Deep Learning tool on the imported raster file
* (Leaving CPU/GPU blank is what worked for virtual Windows 11 guest on Ubuntu)

<img width="85%" alt="image" src="https://github.com/user-attachments/assets/179dd57c-5d9c-4f1f-9aad-f352d0121a87" />

### Advancing the GeoAI model
* Using SAM Segment Everything Model
* Ran two iterations of the Detect Objects Using Deep Learning tool…
 1. using an Max Overlap Value of 0
<img width="85%" alt="image" src="https://github.com/user-attachments/assets/deb64582-bde6-40e6-8514-e2d4c0cff64a" />

 2. Secondly using a Max Overlap Value of 0.6
<img width="85%" alt="image" src="https://github.com/user-attachments/assets/cee04921-3360-459f-bbf5-ff03c86923f6" />

* Compared using the swipe tool (no detectable difference at this scale)
<img width="85%" alt="image" src="https://github.com/user-attachments/assets/559e706d-b89d-4a61-9a50-e45f39cd3405" />

* Python function (Geoprocessing > history > run button > Copy Python Command) within the ai module of the arcpy library
``` arcpy.ia.DetectObjectsUsingDeepLearning(
        in_raster="m_3608343_ne_17_060_20230412.tif",
        # NAIP data from USGS Earth Explorer ^
   out_detected_objects=r"C:\Users\me\Documents\ArcGIS\Projects\geoai\geoai.gdb\m_3608343_ne_1_DetectObjects_sam_06",
        in_model_definition=r"C:\Users\me\Documents\ArcGIS\Projects\geoai\TextSAM.dlpk",
        arguments="text_prompt tree; # <= entered this value
        padding 100;
        batch_size 4;
        box_threshold 0.2;
        text_threshold 0.2;
        tta_scales 1;nms_overlap 0.1",
        run_nms="NMS",
        confidence_score_field="Confidence",
        class_value_field="Class",
        max_overlap_ratio=0.6, # <= 0 to 0.6
        processing_mode="PROCESS_AS_MOSAICKED_IMAGE",
        use_pixelspace="NO_PIXELSPACE",
        in_objects_of_interest=""
    )
```

### Evaluating GeoAI model effectiveness
Switching area of interest to [American Chestnut Foundation orchard in Meadowview, VA](https://tacf.org/meadowview-research-farms/)
Experimented with various keywords as text_prompt for the TextSAM model: `saplings`, `small tree`, `shrub`, `plant`. None detected the saplings effectively. Used `tree`.

<img width="30%" alt="image" src="https://github.com/user-attachments/assets/55171455-8739-4f43-9d81-e25ad6966bfe" />

Tree Detection model on Meadowview orchard - for comparison with TextSAM below

<img width="30%" alt="tree keyword" src="https://github.com/user-attachments/assets/746c93d0-d543-40e9-af38-8e66b952e48e" />

TextSAM model (keyword ‘tree’) with max_overlap set to 0.6

<img width="30%" alt="groundtruth" src="https://github.com/user-attachments/assets/7bd7d285-98cf-4240-999d-5e81565f6571" />

Groundtruth layer (with not all but many saplings marked)

<img width="85%" alt="image" src="https://github.com/user-attachments/assets/40fec79f-378c-4fdf-996d-1216cf86a10e" />

### Smart mapping (using Microsoft Power BI)
* Downloaded tree data (CSV) from https://opendata.cityofnewyork.us/

<img width="35%" alt="image" src="https://github.com/user-attachments/assets/b3e92494-90f7-4d5b-bf44-622b4bc91285" />

<img width="35%" alt="image" src="https://github.com/user-attachments/assets/ababeb1d-eca7-4f59-822f-695431c4fe3a" />

<img width="35%" alt="image" src="https://github.com/user-attachments/assets/6dbaf549-e436-4457-9850-c23fd9299cc5" />


### Smart Mapping for effective model dissemination (using ArcGIS Online)
* Imported 2015_Street_Tree_Census_-_Tree_Data_20250623.csv into Pro 3.4
* Right click > create points from table > XY Table to Point

<img width="35%" alt="image" src="https://github.com/user-attachments/assets/b4645ae7-842a-4894-b31f-7c2df82a6083" />

Feature layer (shared from Pro), aggregated, styled green

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/7419fb3c-8aaf-4cb2-abb8-0b8df52830f5" />

Dashboard: serial chart, indicator, category selector, forest theme
URL (public dashboard): [nytrees](https://pmcg.maps.arcgis.com/apps/dashboards/0ad3aa406ba14a409a74cdaa85ac03ea)

