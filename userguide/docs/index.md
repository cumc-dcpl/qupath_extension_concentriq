<center> Concentriq LS <> QuPath Interface </center>
---
<center>
Gregory A. Wint, MS & Michael L. Miller, MD, PhD
</center>

<br>

The Concentriq-QuPath extension allows users to seamlessly leverage QuPath’s open and versatile
ecosystem with Concentriq LS the DCPL’s supported image management and storage platform. Users no
longer need to download and separately manage local versions of their images.

!!! warning ""
    This software is in active development (beta product). It is provided 'as is' and 'as available' with all faults and without warranty of any kind. The DCPL expressly disclaims all 
    warranties, whether express, implied, or statutory, including but not limited to implied 
    warranties of merchantability, fitness for a particular purpose, and non-infringement.

## **Requirements**

* QuPath (v7.0, Mac OS or Windows).
* Access to DCPL’s Concentriq LS (including internet and supported web browser).

## **Extension Installation**

* Open QuPath and navigate to Extensions > Manage Extensions > Manage Extension Catalogs, then
paste "https://github.com/cumc-dcpl/cumc-dcpl-catalog" into the text input at the bottom, then
click the ‘Add’ button.

![Menu item for managing extensions](img/manage_extensions_item.png)
![Menu item for managing extension catalogs](img/manage_extension_catalogs_image.png)
![Adding a catalog in qupath](img/catalog_add.png)
![Adding a catalog in qupath](img/install_extension_from_catalog.png)

* Once installed, you will see “QuPath Concentriq Extension” item under the Extensions menu.

## Extension Configuration

### *Generate an API key in Concentriq for use with the extension*
* Go to [https://cumc-dcpl.concentriq.proscia.com](https://cumc-dcpl.concentriq.proscia.com/) using a preferred and supported web browser and sign in with your CUMC credentials.
![Sign into Concentriq](img/cq_sign_in_page.png)

* After signing in using your CUMC credentials, click on the menu in the top-right (where your name
and Concentriq role appear), then select “Account Settings”.

![Sign into Concentriq](img/cq_account_settings_menu_option.png)

* On the left side of the screen, under the “Account Settings” menu, click “Manage API Key”

![Sign into Concentriq](img/cq_api_key_creation_screen.png)

* Click “Generate API Key” or “Regenerate API Key”, then copy the generated string.
    - You won’t be able to view this string once you leave this screen, so be sure to store it
somewhere safe.
    - In case you lose it, you can always perform these steps again to generate a new API Key.

!!! warning ""
    TREAT THE API KEY LIKE A PASSWORD – KEEP IT SAFE AND SECURE.

### *Configure initial setup of extension in QuPath*
* Once the Concentriq-QuPath extension is installed, you will notice the top-left or –center (window
title) shows “<username not found>@”. This indicates the extension was installed successfully
![Initial extension configuration state](img/initial_qupath_state.png)

* In the menu bar, select Extension > QuPath Concentriq Extension > Edit Concentriq Configuration.
![Open extension configuration modal](img/qupath_extension_menu_items_no_image_selected.png)

* Enter the API Key generated in Concentriq, the URL for your target Concentriq environment, ‘7’ (do
not include single-quotes) for the ‘App ID for Analysis Export’, and ‘qupath_analysis_sender’ (do
not include single quotes) for the ‘Analysis Requester Username Field Key’, shown below:
![Open extension configuration modal](img/updated_extension_config_modal.png)

* You will know that your credentials (API URL + API Key) are correct when the QuPath window title
displays your username and URL.

## Extension Usage

### *Import Image Repositories from Concentriq into QuPath*
- Click Extensions > QuPath Concentriq Extension > Open Repository Import Dialog. 
- A table displaying all image repositories to which the user has access will appear. Optionally, the 
search bar near the top can be used to narrow down selections based on repository name. Select 
the desired repository and then hit the “Import" button.

![Open extension configuration modal](img/qupath_repository_picker_view.png)

- Once the repository import process completes successfully, the Project tab (left-hand panel of QuPath) will be populated with the repository images.

![Image list of imported project](img/populated_image_picker.png)

- A project is automatically created, and annotation classes associated with the repository are 
retrieved (and displays in the class list section, annotations tab).

![Annotation class list for the selected repository](img/qupath_annotation_class_list_after_import.png)

### *Import Image Annotations from Concentriq into QuPath*
- To open and view an image, double-click any image from the left-hand Project tab. Supported 
annotations are automatically fetched.  See the “Unsupported Functions” and “Annotation 
Transformations” section below to see what annotation types are and are not supported.

![Image from project with annotations](img/annotations_fetched_automatically.png)

### *Export Annotations from QuPath to Concentriq*
##### After modifying or adding new (supported) annotations, these can be transferred into Concentriq.
- Click Extensions > QuPath Concentriq Extension > Export Annotations to Concentriq. 
- Any newly added annotations in QuPath (those not initially imported from Concentriq upon 
double-clicking the desired image) will be created in Concentriq. Any existing annotations that 
have been locally altered using QuPath’s tools will have an update operation performed that may 
update the associated annotation class or the ROI’s geometry. Success is indicated by a pop-up 
message in the bottom-right indicating a successful export.

![Successfully exported annotations message](img/successful_annotation_export_attempt_message.png)

### *Export Analysis Results from QuPath to Concentriq*
##### Share analysis results with others by exporting them to Concentriq.
- In QuPath, select the annotation that contains the analysis results you wish to export.  An 
annotation must be selected when using this feature, otherwise an error will show, as below:

![Error caused by attmepting to export analysis results with non annotation selected](img/attempted_analysis_export_wo_annotation_selected.png)

- Click Extensions > QuPath Concentriq Extension > Export Analysis Results to Concentriq. 
- If the analysis export was successful, you will see a message indicating so in the bottom-right 
corner of the QuPath window, as shown below:

![Successful attmept to export analysis results](img/successful_analysis_result_export_message.png)

- To view the analysis results back in Concentriq LS, navigate to the image and click on the 
“Analyses” tab in the right-side panel, and click the analysis of interest using the last updated date 
and Requester UNI field viewable when clicking into the analysis as a guide.

![Analsyes in side panel](img/analysis_results_panel_items_to_select.png)

- The cells shown will match in color and location what appears in QuPath, as shown below:

![Expanded analysis results in concentriq side panel](img/expanded_analysis_in_panel.png)
![Analysis results in qupath](img/analysis_results_in_qupath.png)

### *Refresh Repository*
##### Retrieve new images added to the Cq repository and new Cq annotations added to the currently opened image.

- To do so, in QuPath’s main menu bar, click Extensions > QuPath Concentriq Extension > Refresh. 
- Any annotations currently being tracked in Cq are updated to reflect the current geometry and 
annotation class shown in Concentriq.  
- Any annotations added in QuPath but not yet exported using the Export Annotations to Concentriq 
are left unchanged. 
- A successful refresh operation is indicated by a popup message appearing in the bottom-right 
corner of the QuPath window

![Successful annotation refresh message](img/successful_annotation_refresh_message.png)

### *Reopening a previously imported repository*

- After a repository is imported into QuPath, it is saved to disk and can be reopened by selecting File > Recent Projects or File > Projects > Open project… 
    - All projects are imported into the QuPath User Directory within a cumc-dcpl folder 
        - e.g Importing a repository on a Windows machine creates a project at 
“C:\Users\<UNI>\QuPath\v0.7\cumc-dcpl\<UNI>\<UNI>_<repository group 
name>_<repository group ID>\<UNI>_<repository name>_<repository ID>” 
- Attempting to re-import a previously imported project may overwrite data, including any analyses 
or annotations that are not supported by Cq. 

## **Unsupported Functions**
* The extension does not support all QuPath features (e.g using the brush tool to turn an existing
polygon into a multi-polygon consisting of distinct, enclosed islands).
* Exporting multi-polygon (a single geometry consisting of multiple unconnected ‘islands’), polyline,
or multi-point annotations from QuPath to Concentriq
* Importing partially intersecting negative regions from Concentriq to QuPath
* Exporting tile-based / TMA-core analysis results from QuPath to Concentriq (cell annotation
results are supported)
* Images added to QuPath are NOT pushed to Cq. Image transfers are one-way (Cq -> QuPath) while
supported annotations are two-way (Cq <-> QuPath).
* Only RGB photometric (bright field) images are currently supported. Multichannel images are NOT
yet supported.
* Image deletions performed in QuPath do not delete the image in Concentriq
* Image deletions performed in Concentriq do not delete the image in QuPath
* Subsequent attempts to load that image in QuPath will produce an error

## **Annotation Transformations**
* Concentriq’s ‘ruler’ annotation type is treated as equivalent to QuPath’s ‘line’
* Concentriq’s ‘pin’ annotation type is treated as equivalent to QuPath’s ‘point’
* Concentriq’s negative region annotations will create a Geometry with holes in QuPath given that
negative region is paired with a positive annotation that it (1) overlaps and (2) shares an annotation
class with
* When importing images that feature negative region annotations the extension will try to alter
slightly those negative region annotations to be fully contained within a positive region that it (1)
overlaps and (2) shares an annotation class with.
* You will have the opportunity to decide if the alterations to a given negative region are
acceptable. See the “Export annotations from QuPath to Concentriq” section for details on
how to save those changes back to Concentriq.
* WARNING: This export process may cause the geometric information assigned to each
negative region to be swapped with another negative region that (1) lies within the
same positive region annotation and (2) has the same annotation class
* In cases where the negative region spills outside of its associated positive region to a large
degree, that negative region is currently ignored when importing annotations to QuPath