# The Basics


### Load a .json file from your local machine
link to the exporters (both repos and downloads).  Talk a bit about how file size affects viewer performance --- It's not just the total number of faces, but also the number of individual meshes that affect latency.

### Load a .json file from a public URL
mention the CORS issue here, and say that dropbox and github are hosts that will work.

### Navigation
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


### Background Color


### Stats


### Lighting
* **Ambient Light Color** This light affects all objects in the THREE.js scene globally.  We set this to a darker grey by default.

* **Point Lights Color** These lights provide relief - without them, objects render completely flat.

* **Shadows** This is still pretty unpolished, but when enabled, shadwos are cast from a fixed light source.  We are planning on providing a Azimuth / Altitude UI to move that source to simulate the sun.  See issue #14.

### View and Selection
Talk generally about selection and attribute display.

* **Zoom Extents**
* **Zoom Selected**
* **Selected Object Color**
* **View**

### Layres
Talk generally about Layers.

