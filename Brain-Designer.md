### Design your own squid brain using the Brain designer tool!

Add new neurons or layers - see how they affect the squid's ability to process his environment

* Use the 'Load Brain' button on the [network tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab) to swap between default and custom brains.
* Custom brains are fully stored within their respective safe files.
* Scientific analysis of the data via the game and/or [save viewer](https://github.com/ViciousSquid/Dosidicus/wiki/save_viewer.py)

```
NOTE: You must SAVE a brain file and then LOAD it manually via the button on the brain network tab.

```

<img src="https://github.com/user-attachments/assets/a7b85e5c-7b6e-4b5f-a2d5-5d6e4ea57cdc" width="700">

#### Launch this tool via the [network tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab) or standalone (`tools/brain_designer.py`)

----------------------------

* Double-click on empty space to add a neuron
* Click on a neuron to select it
* Drag neurons to reposition them
* Shift+drag from one neuron to another to create a connection
* Right-drag to pan the view
* Scroll wheel to zoom in/out
* Delete key to remove selected neuron
* Middle-click on a connection to edit its weight 

### Keyboard Shortcuts

* `G` - Toggle grid display
* `L` - Toggle layer backgrounds
* `W` - Toggle weight labels
* `Home` - Reset view
* `Ctrl+S` - Save design
* `Ctrl+E` - Export


### Workflow
* Start with a template or create layers in the Layers tab
* Add neurons by double-clicking the canvas
* Position neurons within their layers
* Create connections using Shift+drag or the Connections tab
* Adjust connection weights in the Connections tab
* Export using File → Export 
* Load it via the `Load` button on the brain network tab