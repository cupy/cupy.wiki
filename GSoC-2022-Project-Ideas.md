# Google Summer of Code 2022: Project Ideas for CuPy

Thank you for your interest in applying for Google Summer of Code with CuPy!

#### Getting Started

If you are new to CuPy and would like to become familiar with the codebase, take a look at the list of [good-first-issues](https://github.com/cupy/cupy/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) or [NumPy-compatible API tracker issue](https://github.com/cupy/cupy/issues/6078) and try resolving or implementing one of them.

We also recommend joining and discussing with mentors on the CuPy Gitter chat ([gsoc22](https://gitter.im/cupy/gsoc22) room) before submitting your proposal.

#### Notes

On the student registration form, please prefix your title with `CuPy:` and choose `N/A` for "NumFOCUS proposal tag".

## Projects

This year, we are planning to accept 1~2 students in total.
The size of all projects is "medium" (approx. 175 hours.)

### (1) CuPy coverage of NumPy/SciPy functions

#### Description

CuPy covers many of the functions that are provided by NumPy/SciPy, but not all of them. Review the [functions that CuPy doesn't cover yet](https://docs.cupy.dev/en/latest/reference/comparison.html), and implement them in CuPy to use the full speed of the GPU.

#### Mentors

@takagi

#### Difficulty and Requirements

Difficulty: Easy to Medium

Requirements:
* Python 3
* Experience in NumPy/SciPy API
* Understanding of the CUDA semantics (e.g., use of CUDA Toolkit APIs, host/device synchronization)

#### First Steps

Look at the NumPy/SciPy functions that are not yet implemented in CuPy, and prioritize that list by which functions you think will be most helpful and used.

* [Comparison Table](https://docs.cupy.dev/en/stable/reference/comparison.html)
* [Issues with contribution-welcome label](https://github.com/cupy/cupy/issues?q=is%3Aopen+is%3Aissue+label%3A%22contribution+welcome%22)
* Tracker issues for APIs to be implemented
    * NumPy APIs: https://github.com/cupy/cupy/issues/6078
    * SciPy APIs: https://github.com/cupy/cupy/issues/6324
    * Distributions in `cupy.random.Generator`: https://github.com/cupy/cupy/issues/4557

#### Methodology

We expect you to implement the routines in a way that they take advantage of the GPU compute model rather than just copy-pasting NumPy source code. Routines have to be properly documented and with the required tests. Furthermore, we also request to do a performance comparison with NumPy using `cupyx.profiler.benchmark` to avoid merging poorly-performant routines. We expect quality over quantity.

#### Why this is cool

Contributing to CuPy will help everyone in the Python/CUDA ecosystem as CuPy is becoming one of the important building blocks for major projects like [NVIDIA RAPIDS](https://rapids.ai/), [spaCy](https://spacy.io/), and [more](https://github.com/cupy/cupy/wiki/Projects-using-CuPy). You will also get in-depth knowledge of NumPy/SciPy functionality and specifications.

### (2) Automatic generation of type annotation for CuPy APIs

#### Description

CuPy is planning to add type annotations to all public functions, and we are considering the automatic generation of type annotations. The task is to propose an algorithm of type inference for CuPy APIs.

#### Background

1. There is a small difference in the data type rule between NumPy and CuPy, so we can't simply copy and paste NumPy’s type annotation. You can see more details [here](https://docs.cupy.dev/en/stable/user_guide/difference.html#difference-between-cupy-and-numpy)

2. numpy.typing was just introduced in version 1.20, and more features may be added in the future. It is a tedious task to update CuPy’s type annotation every time numpy.typing is updated. So, we are considering reducing the amount of work by automatically (or semi-automatically) generating the type annotations for the cupy APIs.

#### Mentors

@asi1024

#### Difficulty and Requirements

Difficulty: Medium

Requirements:
* Python 3
* Experience in NumPy/SciPy API
* Understanding of static typing

#### First Steps

Please write a concrete example of what type annotation would be useful for type checking. Then consider ideas and concrete algorithms for automatic generation of type annotations. It may be useful to use numpy's type annotation or the unit tests in cupy/tests as hints for automatic generation.
