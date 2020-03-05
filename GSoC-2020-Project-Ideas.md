# Support for New Random Generator interface

## Description

The new API for random number generation (`numpy.random.Generator`) has been introduced in NumPy 1.17 ([NEP19](https://numpy.org/neps/nep-0019-rng-policy.html), [Random sampling API](https://docs.scipy.org/doc/numpy/reference/random/index.html)). Participants are expected to implement the equivalent API for CuPy.

## Mentors

@kmaehashi

## Difficulty and Requirements

Difficulty: Easy to Medium

Requirements: 

* Python
* NumPy API (especially `numpy.random.*`)
* CUDA

## First Steps
Support `rand` and `randn`.  CUDA has host APIs for uniform/normal random generation.

## Why this is cool
The new API will abstract the reproducibility of RNGs and may allow further performance improvement.
# Support for NumPy generalized ufuncs

## Description
Support a similar feature to Generalized Universal Function NumPy supports ([NEP 5](https://numpy.org/neps/nep-0005-generalized-ufuncs.html)).

This requires to abstract the current CuPy core functions base-schema (ufunc) to work with sub-arrays instead of single elements.

## Mentors

@asi1024, @emcastillo 

## Difficulty and Requirements
Difficulty: Hard

Requirements:
* Python
* NumPy API

## First Steps

- Understand the universal function and generalized universal function NumPy API.
- Study how CuPy implements the universal function schema through the Elementwise and Reduction kernels.
- Propose the changes needed to such kernels to support the generalized paradigm.
- Implement and test.

## Why this is cool

Gufunc describes how the operation is broadcasted.  While there can be multiple ways to parallelize a gufunc in GPU. Moreover, this will allow several CuPy functions to support new options such as computation in certain axes without needing to modify the specific function code.


# Out-of-core memory management for CuPy arrays

## Description
To load/store large array directly from/to CPU or to use multiple GPU in an operation.

In this project, you will modify cupy to use several GPUs at the same time and schedule the appropriate data transfers to effectively overlap with computation. Moreover, you will have to figure out the correct mapping of CuPy N-d arrays to the memory space of several GPUs.

## Mentors

@emcastillo 

## Difficulty and Requirements
Difficulty: Hard

Requirements:
- CUDA kernel programming
- Python
- C++
- Solid knowledge of parallel computing and memory management.

## First Steps
- Understand CuPy device API, memory allocation and Elementwise, Reduction kernels.

## Why this is cool
This will allow using multiple GPUs in single CuPy operations increasing performance. 
Also, it will reduce the problems using very large arrays in GPUs with low memory. Making CuPy faster and more versatile.

# numba.cuda.jit -like raw kernel definition

## Description
CuPy supports user-defined CUDA kernels written in C/C++.
This is very powerful yet difficult to write for general Python programmers.

In this project, you will implement a decorator (or whatever) with which users can define custom CUDA kernels with Python language.

See [`numba.cuda.jit`](https://numba.pydata.org/numba-doc/latest/cuda-reference/kernel.html) for a quick view of what this feature would be like.

Note that it's different from `cupy.fuse`: In `cupy.fuse` users write array operations, while in this feature users write more low-level code that closely corresponds to CUDA code.

## Mentors

@asi1024

## Difficulty and Requirements
Difficulty: Hard

Requirements:
* Python
* CUDA
* Basic knowledge of program transformation theory

## First Steps
* Learn `cupy.RawKernel` implementation in CuPy.
* Learn `numba.cuda.jit`.
* Discuss the design with the mentor.
* Implement it.

## Why this is cool
The feature allows users to write CUDA kernels in Python language.  This improves usability.


# CuPy coverage of NumPy functions

## Description

CuPy covers many of the functions that are provided by NumPy, but not all of them. Review the [NumPy functions that CuPy doesn't cover yet](https://docs-cupy.chainer.org/en/latest/reference/comparison.html), and implement them in CuPy to use the full speed of the GPU.


## Mentors

@kmaehashi, @asi1024

## Difficulty and Requirements
Difficulty: Easy to Medium

Requirements: 

* Python
* NumPy API
* CUDA

## First Steps
Look at the Numpy functions that are not yet implemented in CuPy, and prioritize that list by which functions you think will be most helpful and used.

## Methodology
We expect you to implement the routines in a way that they take advantage of the GPU compute model rather than just copy-pasting NumPy source code. Routines have to be properly documented and with the required tests.
Furthermore, we also request to do a performance comparison with NumPy using `cupyx.time.repeat` to avoid merging poorly-performant routines. We expect quality over quantity.

## Why this is cool
Get in-depth knowledge of Numpy functionality. Learn to implement standard mathematical functions in cuDNN for maximum speed. Build relationships with coders in a top tier startup in Japan.
