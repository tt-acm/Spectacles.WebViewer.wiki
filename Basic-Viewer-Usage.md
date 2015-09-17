# The Basics
This page will document how to use the full page viewer application.  Most of the functionality we outline below is accessed in the dropdowns located in the app's upper left hand corner.
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/UI.PNG) 

### Table of Contents
[Navigation](https://github.com/tt-acm/Spectacles.WebViewer/wiki/Basic-Viewer-Usage#navigation)  
[Open Files](https://github.com/tt-acm/Spectacles.WebViewer/wiki/Basic-Viewer-Usage#open-files)  
[Scene Controls](https://github.com/tt-acm/Spectacles.WebViewer/wiki/Basic-Viewer-Usage#scene-controls)  
[Lighting](https://github.com/tt-acm/Spectacles.WebViewer/wiki/Basic-Viewer-Usage#lighting)  
[View and Selection](https://github.com/tt-acm/Spectacles.WebViewer/wiki/Basic-Viewer-Usage#view-and-selection)  
[Layers](https://github.com/tt-acm/Spectacles.WebViewer/wiki/Basic-Viewer-Usage#layers)  

# Navigation
The Spectacles viewer uses the THREE.js OrbitControls controller to allow for intuitive navigation within the 3d model.  

**When using a mouse:** 
* click and drag to rotate
* right-click and drag to pan
* scroll to zoom
* click on an object to select it

**When using a touch screen:** 
* single-finger drag to rotate
* triple-finger drag to pan
* pinch to zoom
* touch an object to select it  


#Open Files
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/OpenFiles.PNG)

### Load a .json file from your local machine
First things first - we need a Spectacles.json file to view.  Get your hands on an exporter for either Grasshopper or Revit and export a .json file.  Or download one from the /samples directory in this repo (make sure to download the raw file from github).

Once you have a .json file on your machine, fire up the viewer and press the File > Open Spectacles Files button.  Then, select a file from your hard drive using the 'Choose File' button in the dialog box.  
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/OpenFiles_2.PNG)

### Load a .json file from a public URL
Spectacles can also open files that are hosted on the web.  Because of security issues concerning json data, only certain hosts can serve .json files properly.  Dropbox public files work, as do raw json files served from Github.  To load a hosted file, paste it's URL into the files dialog, and press 'Open from URL'.

# Scene Controls
### Background Color
Use this control to set the background color of the scene.  
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/BackgroundColor.PNG)

### Stats
Toggle this setting to show the stats element in the lower left hand corner of the viewer.  This shows how fast the model is currently running in the browser.  
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/Stats.PNG)

# Lighting
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/LightingUI.PNG)  
What THREE.js renders on the screen is computed using a camera, lights, geometries and materials.  A detailed discussion of how this works is certainly beyond the scope of this wiki - please read up on threejs.org for more info.  Suffice it to say that all scenes need some lights, and Spectacles includes a lighting rig that should work for most AEC applications.

### Ambient Light Color
This light affects all objects in the THREE.js scene globally.  We set this to a darker grey by default.

### Point Lights Color
These lights provide relief - without them, objects render completely flat.

### Shadows 
This is still pretty unpolished, but when enabled, shadows are cast from a fixed light source.  We are planning on providing a Azimuth / Altitude UI to move that source to simulate the sun.  See issue #14.

# View and Selection
![](https://raw.githubusercontent.com/tt-acm/Spectacles.WebViewer/gh-pages/docs/wiki%20assets/ViewAndSelectionUI.PNG)
Spectacles provides a few functions to control view within the model.  Authors can define views in their .json files using the exporters, and these views will be able to be recalled in Spectacles' Views dropdown.  Objects in the model can be selected by pointing and clicking, and if they have any attributes, we'll display those in a little pop-up window.  Users can zoom to the extents of a model, zoom in to a selected object, and can specify the color of the selected object.

### Zoom Extents
This command zooms the camera out so it can see everything in the scene.

### Zoom Selected  
This command zooms in to the currently selected object, and centers the model's rotation on that object.  Very useful for navigating in large models!

### Selected Object Color 
Use this control to specify the selected object's color. 

### Views Dropdown
This control is populated with views that were defined in the exported .json file.

# Layers  
![](https://github.com/tt-acm/Spectacles.WebViewer/blob/gh-pages/docs/wiki%20assets/LayersUI.PNG)  
This dropdown is populated with all of the layers that exist in a model.  Layers can be specified in Grasshopper, and are automatically populated in the Revit Exporter using Revit's element category system.