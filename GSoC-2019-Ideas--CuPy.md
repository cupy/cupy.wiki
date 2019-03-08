GSoC 2019 Ideas

# CuPy

CuPy is an open-source matrix library accelerated with NVIDIA CUDA. It also uses CUDA-related libraries including cuBLAS, cuDNN, cuRand, cuSolver, cuSPARSE, cuFFT and NCCL to make full use of the GPU architecture.

# FFT Functions Expansion for CuPy

The functionality in Numpy for FFT is greater than CuPy, but CuPy is intended to be a drop-in replacement to move calculations from the CPU to an NVIDIA GPU. For this project, you will increase the compatibility of CuPy and Numpy, so CuPy can accelerate even more calculations by leveraging GPUs.

## Mentors

@asi1024

To discuss, please join the [Chainer Slack workspace](https://bit.ly/join-chainer-slack)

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

CuPy Benchmark

CuPy coverage of Numpy functions

Cupy automatic fallback to Numpy