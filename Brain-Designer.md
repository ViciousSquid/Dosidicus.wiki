### Design your own squid brain using the Brain designer tool!

Add new neurons or layers - see how they affect the squid's ability to process his environment

* Use the 'Load Brain' button on the [network tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab) to swap between default and custom brains.
* All contained in  one zip file! share your brains!
* Scientific analysis of the data via the game and/or [save viewer](https://github.com/ViciousSquid/Dosidicus/wiki/save_viewer.py)

```
NOTE: You must EXPORT a brain file ( File>Export to Dosidicus... ) and then LOAD it manually via the button on the brain network tab.

```


<img src="https://github.com/user-attachments/assets/2c29dae0-cb08-42a7-8577-48e4c0adabc1" width="500">

--------------------------

### `Output bindings` can be used to create simple IF THEN behaviours for the squid:

EXAMPLES:
```
IF can_see_food THEN create an ink cloud
IF happiness = <30 THEN pick up a rock
IF anxiety = >60 THEN seek plant
```
<img src="https://github.com/user-attachments/assets/d15321ca-cc53-44f8-bc45-c4f787995f38" width="300">


------------------------

### `Generate sparse network`

The 'generate sparse network' button creates biologically-inspired neural networks using the core 8 neurons. Each generated brain is unique and randomised.

<img src="https://github.com/user-attachments/assets/08f3ab4a-5790-4df6-b5dd-59547039cfe1" width="300">





#### Launch this tool via the [network tab](https://github.com/ViciousSquid/Dosidicus/wiki/Network-Tab) or standalone (`src/brain_designer.py`)
