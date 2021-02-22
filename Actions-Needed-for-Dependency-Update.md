# CUDA

```
- [] Read [CUDA Release Notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html).
- [] Prepare test environment: update CUDA driver in Linux (Jenkins) / Windows (FlexCI) test infrastructure (ask @kmaehashi).
- [] Update chainer-test to include the CUDA version.
- [] Update compute capability support.
  - [] Check [NVRTC Reference (--gpu-architecture option)](https://docs.nvidia.com/cuda/nvrtc/index.html#group__options) and change the minimum value of supported compute capability defined in [cupy/cuda/compiler.py](https://github.com/cupy/cupy/blob/master/cupy/cuda/compiler.py) if needed.
  - [] Backport
- [] Update bundled FP16 header files.
  - [] Copy FP16 header files to `cupy/core/include/cupy/_cuda/`, then update `cupy/core/core.pyx` to use it.
  - [] Backport
- [] Update the library installer
  - [] Fix `cupyx/tools/install_library.py`
  - [] Backport
- [] Wheel distribution
  - [] Update cupy-release-tools
  - [] Ask PyPI team to increase the limit
- [] Documentation
  - [] Update Requirmenets section in [Installtion Guide](https://docs.cupy.dev/en/latest/install.html)
  - [] Add new wheel package to `README.md`.
  - [] Add new wheel package to the [website](https://cupy.dev).

```
