#### New in v2.6.1.2 (experimental)

[compute_backend.py](https://github.com/ViciousSquid/Dosidicus/blob/2.6.3.0_LatestVersion/src/compute_backend.py) allows hardware acceleration for neural calculations by changing one line:

in `config.ini`:

```
[Compute]

backend = numpy
```

 Options:
-    `numpy`  - default, no extra dependencies
-    `onnx`   - enables hardware AI accelerator support via ONNX Runtime

auto-selects `DirectML`, `OpenVINO`, `QNN`, or falls back to `numpy` if no runtime is present.

#### _This is totally unnecessary unless dealing with a hypothetical simulation with hundreds of thousands of neurons_

---------------------------------

requires runtime to be installed (refer to the following list:)

#### Recommended ONNX runtime packages by platform:

- **Windows** | _NVIDIA + AMD + Intel GPU + NPU (DirectML)_ | `pip install onnxruntime-directml`

- **Windows** | _NVIDIA only (maximum CUDA performance)_ | `pip install onnxruntime-gpu`

- **Windows** | _Qualcomm 8CX / SQX / Snapdragon (NPU)_ | `pip install onnxruntime-qnn`

- **macOS** | _Apple Silicon and Intel Macs_ | `pip install onnxruntime`

- **Linux** | _NVIDIA GPUs_ | `pip install onnxruntime-gpu`

- **Linux** | _AMD GPUs_ | Use the ROCm/MIGraphX build (see [ONNX Runtime docs](https://onnxruntime.ai/docs/execution-providers/MIGraphX-ExecutionProvider.html))

```

If no runtime is installed, the default `numpy` will be used (neural calculations performed on CPU)
ONNX support is NEW and EXPERIMENTAL - Please report issues!
```

-------------------------------

The Brain Tool **About Tab** displays which `backend` is being used: _(version 2.6.2.0+)_

<img src="https://github.com/user-attachments/assets/ab5dcdc7-c224-43e1-ab01-59ef5480d0aa" width="300">



