## Build WebNN EP for ONNXRuntime native

Follow [Build ONNX Runtime for inferencing
](https://onnxruntime.ai/docs/build/inferencing.html#build-onnx-runtime-for-inferencing)

The preview of WebNN EP is hosted at https://github.com/huningxin/onnxruntime/tree/webnn_ep

Before building WebNN EP, add path of WebNN native out to the env's PATH:
```
set PATH=<path_to_webnn_native_out>;%PATH%
```

The build instructions:
```shell
git clone --recursive https://github.com/huningxin/onnxruntime
cd onnxruntime
.\build.bat --config RelWithDebInfo --parallel --use_webnn --webnn_native_path=<path_to_webnn_native_out>
```
Note: please use '/' separator instead of '\\' for `path_to_webnn_native_out`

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

Follow [ONNXRuntime Web Build instructions](https://github.com/microsoft/onnxruntime/blob/master/js/README.md#build-2) to build the original wasm build. This step ensure the dependencies such as emsdk to be installed.

Use the custom emscripten with WebNN support
```shell
cd cmake/external/emsdk/upstream
mv emscripten emscripten_backup
git clone https://github.com/huningxin/emscripten.git
cd emscripten
git checkout -b webnn_2.0.26 origin/webnn_2.0.26
npm install
```

Enable WebNN EP by appending `--use_webnn`. e.g.
```shell
./build.sh --config Release --build_dir=build_wasm --build_wasm --use_webnn --skip_tests --disable_wasm_exception_catching --disable_rtti --parallel
```