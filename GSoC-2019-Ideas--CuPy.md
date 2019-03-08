GSoC 2019 Ideas

# CuPy

CuPy is an open-source matrix library accelerated with NVIDIA CUDA. It also uses CUDA-related libraries including cuBLAS, cuDNN, cuRand, cuSolver, cuSPARSE, cuFFT and NCCL to make full use of the GPU architecture.

# FFT Functions Expansion for CuPy

The functionality in Numpy for FFT is greater than CuPy, but CuPy is intended to be a drop-in replacement to move calculations from the CPU to an NVIDIA GPU. For this project, you will increase the compatibility of CuPy and Numpy, so CuPy can accelerate even more calculations by leveraging GPUs.

## Mentors

@asi1024

To discuss, please join the [Chainer Slack workspace](https://bit.ly/join-chainer-slack) and join the #beginnner-cupy channel.

## Difficulty and Requirements

**Medium**

You need know:

* Python
* Numpy
* Machine learning code basics
* Git (optional)
* cuDNN (optional)

## First Steps

Survey the gap between Numpy FFT functions and CuPy FFT functions, and assess which functions should be added to CuPy and which functions are most important. Familiarize yourself with CuPy coding style and implement the missing functions.

## Why this is cool

Help bring Numpy syntax coding into the modern age of GPU calculations by adding advanced FFT functions into CuPy. Expand the number of functions available for use on the GPU to allow more code to execute transparently on the GPU. Build relationships with coders in a top tier startup in Japan.

# Formalize CuPy Benchmark for code testing

Currently, when doing Continuous Integration testing for CuPy, there isn't a good estimator for the speed of the code. CuPy is all about improved speed of calculation on the GPU, so speed matters. Develop a comprehensive benchmark for CuPy to help assess how much speed enhancements help, and make sure that other code changes don't damage performance.

## Mentors

@asi1024

To discuss, please join the [Chainer Slack workspace](https://bit.ly/join-chainer-slack) and join the #beginnner-cupy channel.

## Difficulty and Requirements

**Difficult**

You need know:

* Python
* Numpy
* Machine learning code basics
* Git (optional)
* cuDNN (optional)

## First Steps

Look at other speed benchmarks used for comparison, and review the typical calculation done with CuPy to come up with a number of functions to be included in the benchmark.

## Why this is cool

Make sure GPU calculations are getting the most out of the GPU. Learn how to build a speed test benchmark that will be executed with every merge into CuPy. Build relationships with coders in a top tier startup in Japan.


# CuPy coverage of Numpy functions

CuPy covers many of the functions that are provided by Numpy, but not all of them. Review the Numpy functions that CuPy doesn't cover yet, and implement them in CuPy to use the full speed of the GPU.

## Mentors

@asi1024

To discuss, please join the [Chainer Slack workspace](https://bit.ly/join-chainer-slack) and join the #beginnner-cupy channel.

## Difficulty and Requirements

**Medium**

You need know:

* Python
* Numpy
* Machine learning code basics
* cuDNN
* Git (optional)

## First Steps

Look at the Numpy functions that are not yet implemented in CuPy, and prioritize that list by which functions you think will be most helpful and used.

## Why this is cool

Get an in depth knowledge of Numpy functionality. Learn to implement standard mathematical functions in cuDNN for maximum speed. Build relationships with coders in a top tier startup in Japan.

# Cupy automatic fallback to Numpy

Create an automatic fallback mode for CuPy, so that if a Numpy function is called that is not yet implemented in CuPy, it will automatically use the Numpy function. Introduce a mechanism to enable/disable the fallback mode, e.g. to avoid unnoticed performance degradation due to hidden synchronizations and transfers. It could be a flag, function, etc.

## Mentors

@asi1024

To discuss, please join the [Chainer Slack workspace](https://bit.ly/join-chainer-slack) and join the #beginnner-cupy channel.

## Difficulty and Requirements

**Difficult**

You need know:

* Python
* Numpy
* Machine learning code basics
* Git (optional)
* cuDNN

## First Steps

Look for other programs that have a fall back mode to see how implemented, and review the CuPy code to see how something similar could be implemented.

## Why this is cool

Greatly increase the applicability of CuPy by providing the final measure that ensures CuPy can do everything Numpy can do, just faster. Build relationships with coders in a top tier startup in Japan.
