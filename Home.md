# [OpenVINO™ Toolkit](https://docs.openvino.ai/) Wiki

## General resources

* [[Getting started|GettingStarted]]
* [[Contribute|Contribute]]
  * [[Google Summer of Code|Google-Summer-Of-Code]]
    * [[Project ideas for 2025|Project ideas for 2025]]
    * [[Projects already implemented (2022-2024)|OpenVINO at Google Summer Of Code in the past]]

## How to build

* [Building for different OSes](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build.md)
  * [Windows systems](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_windows.md)
  * [Linux Systems](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_linux.md)
  * [macOS Systems for Intel CPU](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_mac_intel_cpu.md)
  * [macOS Systems for Apple Silicon](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_mac_arm.md)
  * [Android Systems](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_android.md)
  * [Raspbian Stretch OS](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_raspbian.md)
  * [WebAssembly](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_webassembly.md)
* [Building in a Docker image](https://github.com/openvinotoolkit/docker_ci/tree/master/dockerfiles/ubuntu18/build_custom)
* [Installing](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/installing.md)
* [Building documentation](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/building_documentation.md)
* [CMake options for custom compilation](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/cmake_options_for_custom_compilation.md)
* [Conditional compilation for particular models](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/conditional_compilation.md)
* [Building static libraries](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/static_libaries.md)

## Developer documentation

* OpenVINO Architecture
* [Frontends](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/README.md)
    * [TensorFlow Frontend](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/tensorflow/README.md)
    * [PyTorch Frontend](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/pytorch/README.md)
    * [ONNX Frontend](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/onnx/README.md)
    * [PaddlePaddle Frontend](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/paddle/README.md)
* [CPU plugin](https://github.com/openvinotoolkit/openvino/blob/master/src/plugins/intel_cpu/README.md)
* [GPU plugin](https://github.com/openvinotoolkit/openvino/blob/master/src/plugins/intel_gpu/README.md)
* [HETERO plugin architecture](https://github.com/openvinotoolkit/openvino/blob/master/src/plugins/hetero/README.md)
* [[MULTI plugin architecture|Multi-Arch]]
* [AUTO plugin architecture](https://github.com/openvinotoolkit/openvino/blob/master/src/plugins/auto/README.md)
* [Snippets](https://github.com/openvinotoolkit/openvino/blob/master/src/common/snippets/README.md)
    * [SnippetS design guide](https://github.com/openvinotoolkit/openvino/blob/master/src/common/snippets/docs/snippets_design_guide.md)
    * [CPU target for SnippetS code generator](https://github.com/openvinotoolkit/openvino/blob/master/src/common/snippets/docs/snippets_cpu_target.md)
* [[Proxy plugin (Concept)|Proxy-plugin-(concept)]]

### Tests

* [How to measure test coverage?](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/test_coverage.md)
* [Conformance tests](https://github.com/openvinotoolkit/openvino/blob/master/src/tests/functional/plugin/conformance/test_runner/README.md)
