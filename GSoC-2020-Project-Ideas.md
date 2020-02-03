# Support for New Random Generator interface

## Description

The new API for random number generation (`numpy.random.Generator`) has been introduced in NumPy 1.17 ([NEP19](https://numpy.org/neps/nep-0019-rng-policy.html), [Random sampling API](https://docs.scipy.org/doc/numpy/reference/random/index.html)). Participants are expected to implement the equivalent API for CuPy.

## Mentors

Kenichi Maehashi (@kmaehashi)

## Difficulty and Requirements

Difficulty: Easy to Medium

Requirements: 
You need to have knowledge or experience with:

* Python
* NumPy API (especially `numpy.random.*`)
* CUDA

## First Steps
Support `rand` and `randn`.  CUDA has host APIs for uniform/normal random generation.

## Why this is cool

# Support for NumPy generalized ufuncs

## Description
Support a similar feature to Generalized Universal Function NumPy supports ([NEP 5](https://numpy.org/neps/nep-0005-generalized-ufuncs.html)).

## Mentors
Akifumi Imanishi (@asi1024)
@emcastillo 

## Difficulty and Requirements
Difficulty: Hard

Requirements:
* Python
* NumPy API

## First Steps


## Why this is cool
Gufunc describes how the operation is broadcasted.  While there can be multiple ways to parallelize a gufunc in GPU. Moreover, this will allow several CuPy functions to support new options such as computation in certain axes without needing to modify the specific function code.


# Out-of-core memory management for CuPy arrays

## Description
To load/store large array directly from/to CPU or to use multiple GPU in an operation.

In this project, you will modify cupy to use several GPUs at the same time and schedule the appropriate data transfers to effectively overlap with computation. Moreover, you will have to figure out the correct mapping of the N-d arrays to the memory space of several GPUs.

Requirements:
- CUDA kernel programming
- Python
- C++
- Solid knowledge of parallel computing and memory management.

## Mentors

@emcastillo 

## Difficulty and Requirements
Difficulty: Hard

## First Steps
- Understand CuPy device API, memory allocation and Elementwise, Reduction kernels.

## Why this is cool
This will allow using multiple GPUs in single CuPy operations increasing performance. 
Also, it will reduce the problems using very large arrays in GPUs with low memory. Making CuPy faster and more versatile.

# numba.cuda.jit -like raw kernel definition

## Description
CuPy supports user-defined CUDA kernels written in C/C++.
This is very powerful yet difficult to write for general Python programmers.

In this project, you will implement a decorator (or whatever) with which users can define a custom CUDA kernel with Python language.

See [`numba.cuda.jit`](https://numba.pydata.org/numba-doc/latest/cuda-reference/kernel.html) for a quick view of what this feature is.

## Mentors

Akifumi Imanishi (@asi1024)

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
The feature allows users to write CUDA kernel in Python language.  This improves usability.


# CuPy coverage of NumPy functions

## Description

CuPy covers many of the functions that are provided by NumPy, but not all of them. Review the [NumPy functions that CuPy doesn't cover yet](https://docs-cupy.chainer.org/en/latest/reference/comparison.html), and implement them in CuPy to use the full speed of the GPU.


## Mentors

Kenichi Maehashi (@kmaehashi)
Akifumi Imanishi (@asi1024)

## Difficulty and Requirements
Difficulty: Easy to Medium

Requirements: 

* Python
* NumPy API
* CUDA

## First Steps
## Why this is cool

