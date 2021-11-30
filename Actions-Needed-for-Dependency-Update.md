These issue templates are used as a TODO list for the dependency upgrade.

TODO: add task lists when dropping support for outdated dependencies.

# CUDA

```
## [Tasks](https://github.com/cupy/cupy/wiki/Actions-Needed-for-Dependency-Update)

- [ ] Read [CUDA Release Notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html).
- [ ] Update CUDA driver in FlexCI (Linux/Windows) test infrastructure (ask @kmaehashi).
- [ ] Add FlexCI configuration for the CUDA version.
- [ ] Update compute capability support.
  - [ ] Check [NVRTC Reference (--gpu-architecture option)](https://docs.nvidia.com/cuda/nvrtc/index.html#group__options) and change the maximum value of supported compute capability defined in [cupy/cuda/compiler.py](https://github.com/cupy/cupy/blob/master/cupy/cuda/compiler.py) (`_nvrtc_max_compute_capability`) and `_cc_major_map` in `cupy/fft/_callback.pyx`, if needed.
  - [ ] Check [NVCC Reference (--generate-code)](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#options-for-steering-gpu-code-generation-generate-code) and change the list of architectures in [cupy_setup_build.py](https://github.com/cupy/cupy/blob/master/install/cupy_builder/cupy_setup_build.py) (`_arch_list`) if needed.
  - [ ] Backport.
- [ ] Update bundled FP16 header files.
  - [ ] Copy FP16 header files to `cupy/_core/include/cupy/_cuda/`, then update `cupy/_core/core.pyx` to use it.
  - [ ] Backport.
- [ ] Update library installer.
  - [ ] Fix `cupyx/tools/install_library.py`.
  - [ ] Backport.
- [ ] Wheel distribution
  - [ ] Update cupy-release-tools.
  - [ ] Add the package to [duplicate detection](https://github.com/cupy/cupy/blob/master/cupy/_environment.py).
  - [ ] Backport.
- [ ] Documentation
  - [ ] Add new wheel package to [Installation Guide](https://docs.cupy.dev/en/latest/install.html) and `README.md`. Update requirements in the installation guide.
  - [ ] Backport.
  - [ ] Add new wheel package to the [website](https://cupy.dev).
- [ ] Implement or create an issue to support new features, if applicable.
```

# ROCm

```
## [Tasks](https://github.com/cupy/cupy/wiki/Actions-Needed-for-Dependency-Update)

- [ ] Read [ROCm Release Notes](https://rocmdocs.amd.com/en/latest/Current_Release_Notes/Current-Release-Notes.html).
- [ ] Add FlexCI configuration for the ROCm version.
- [ ] Wheel distribution
  - [ ] Update cupy-release-tools.
  - [ ] Add the package to [duplicate detection](https://github.com/cupy/cupy/blob/master/cupy/_environment.py).
  - [ ] Backport.
- [ ] Documentation
  - [ ] Add new wheel package to [Installation Guide](https://docs.cupy.dev/en/latest/install.html) and `README.md`. Update requirements in the installation guide.
  - [ ] Backport.
  - [ ] Add new wheel package to the [website](https://cupy.dev).
- [ ] Implement or create an issue to support new features, if applicable.
```

# CUDA Libraries (cuTENSOR / cuSPARSELt / NCCL / cuDNN)

```
## [Tasks](https://github.com/cupy/cupy/wiki/Actions-Needed-for-Dependency-Update)

- [ ] Read Release Notes ([cuTENSOR](https://docs.nvidia.com/cuda/cutensor/index.html#changelog) / [cuSPARSELt](https://docs.nvidia.com/cuda/cusparselt/release_notes.html) / [cuDNN](https://docs.nvidia.com/deeplearning/cudnn/release-notes/index.html) / [NCCL](https://docs.nvidia.com/deeplearning/sdk/nccl-release-notes/index.html)).
- [ ] Update FlexCI configuration to test the version. 
  - [ ] Fix `.pfnci/schema.yaml` and `.pfnci/matirx.yaml`
  - [ ] Backport.
- [ ] Update the library installer.
  - [ ] Fix `cupyx/tools/install_library.py`.
  - [ ] Backport.
- [ ] Documentation
  - [ ] Update Requirements section in [Installation Guide](https://docs.cupy.dev/en/latest/install.html)
  - [ ] Backport.
- [ ] Implement new features using the version, if any.
```

# Python

```
## [Tasks](https://github.com/cupy/cupy/wiki/Actions-Needed-for-Dependency-Update)

- [ ] Read Release Notes
- [ ] Ask fastrlock to release wheels (e.g., https://github.com/scoder/fastrlock/issues/11)
- [ ] Update FlexCI schema/matrix to run test against new Python version. (note: Some Python libraries may not be supported with the newer versions of Python. In that case you should also limit the library version.)
- [ ] Wheel distribution
  - [ ] Update cupy-release-tools.
  - [ ] Add new Python matrix to the Jenkins job configuration for ROCm build (`other_cupy_release_builder`).
- [ ] Documentation
  - [ ] Update Requirements section in [Installation Guide](https://docs.cupy.dev/en/latest/install.html)
- [ ] Update CuPy codebase.
  - [ ] Update package Classifier in `setup.py`.
  - [ ] Backport.
```

# Cython

```
## [Tasks](https://github.com/cupy/cupy/wiki/Actions-Needed-for-Dependency-Update)

- [ ] Read [ChangeLog](http://docs.cython.org/en/latest/src/changes.html).
- [ ] Update FlexCI schema/matrix to use test against new version.
- [ ] Wheel distribution
  - [ ] Update cupy-release-tools.
- [ ] Update `cupy_setup_build.py` and documentation if the upgrade is mandatory.
  - [ ] Change the minimum version in `cupy_setup_build.py`.
  - [ ] Update Requirements section in [Installation Guide](https://docs.cupy.dev/en/latest/install.html).
  - [ ] Backport (only when needed, as this changes the users' requirement)
- [ ] Update CuPy codebase (if needed) and backport.
```

# Other Python Libraries (NumPy, SciPy, ...)

```
## [Tasks](https://github.com/cupy/cupy/wiki/Actions-Needed-for-Dependency-Update)

- [ ] Read Release Notes.
- [ ] Update FlexCI schema/matrix to test against the version.
- [ ] For NumPy/SciPy, update requirements in `setup.py`.
  - [ ] Update the pinned upper bound version (see #4773)
  - [ ] Backport.
- [ ] Update documentation
  - [ ] Update Requirements section in [Installation Guide](https://docs.cupy.dev/en/latest/install.html). The baseline version must be updated in the development branch.
  - [ ] Update `docs/requirements.txt` to use the latest versions.
  - [ ] Backport. Do not update the baseline version in backport.
- [ ] Update CuPy codebase (if needed) and backport.
```

