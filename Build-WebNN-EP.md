## Build WebNN EP for ONNXRuntime native

Follow [Build ONNX Runtime for inferencing
](https://onnxruntime.ai/docs/build/inferencing.html#build-onnx-runtime-for-inferencing)

```shell
git clone --recursive https://github.com/Microsoft/onnxruntime
cd onnxruntime
.\build.bat --config RelWithDebInfo --parallel
```

Build WebNN EP

```shell
.\build.bat --config RelWithDebInfo --parallel --use_webnn --webnn_native_path=<path_to_webnn_native_out>
```

You can also build other EPs together, e.g. [DirectML EP](https://onnxruntime.ai/docs/build/eps.html#directml)

```shell
.\build.bat --config RelWithDebInfo --parallel --use_dml --use_webnn --webnn_native_path=<path_to_webnn_native_out>
```

Run ONNX model test, e.g. with WebNN EP

```shell
build\Windows\RelWithDebInfo\RelWithDebInfo>onnx_test_runner.exe -e webnn <path_to_onnx_model_with_test_data>
```

Run ONNXRuntime perf test, e.g. with WebNN EP

```shell
build\Windows\RelWithDebInfo\RelWithDebInfo>onnxruntime_perf_test.exe -I -r 200 -e webnn <path_to_onnx_model>
```

Use `-e dml` to test DirectML EP.

## Build WebNN EP for ONNXRuntime Web



```shell
```