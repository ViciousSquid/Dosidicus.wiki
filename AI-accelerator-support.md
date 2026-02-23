#### New in v2.6.1.2_onnx (experimental)

in the config.ini file: 


```
[Compute]

backend = numpy
```


 Options:
-    `numpy`  - default, no extra dependencies
-    `onnx`   - enables hardware AI accelerator support via ONNX Runtime

---------------------------------

(requires: `pip install onnxruntime`)

(for DirectML/NPU on Windows: `pip install onnxruntime-directml`)

(for 8CX/Snapdragon on Windows: `pip install onnxruntime-qnn`)

(for NVIDIA on Windows + Linux: `pip install onnxruntime-gpu`)

Falls back to numpy silently if `onnxruntime` is not installed.

-------------------------------

The Brain Tool Network Tab displays which backend is being used in (top right)