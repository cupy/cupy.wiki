## General Coding Standards

See also: [Coding Guidelines](https://docs-cupy.chainer.org/en/latest/contribution.html#coding-guidelines).

Here are conventions not covered by the documentation above:

* Naming
  * Do not prefix local variables with `_` (e.g., `_op` is invalid).
  * Prefix `_` for undocumented internal objects.
    * Public CuPy submodules should not have public imports, e.g. `import warnings` should be `import warnings as _warnings`.

* Literals
  * Use `tuple` for a static list instead of `list`, e.g. `for item in ('a', 'b', 'c'):`.
  * Do not instantiate an empty list or dict using `list()` or `dict()`. Use `[]` or `{}` for consistency.
  * Use `'` instead of `"` for string literals, except for docstrings and strings containing `'`.
  * Use f-strings instead of `str.format`.

* Docstrings
  * Use NumPy-style documentation. Currently, most functions are using Google-style but we will gradually migrate to the NumPy-style. (see https://github.com/cupy/cupy/issues/5437)

* Tests
  * Do not use `testing.gpu` marker for new test codes. Some existing tests are annotated with `testing.gpu` for historical reasons, but such markers can be removed upon refactoring.

* Others
  * Use list/generator comprehension instead of `map()` or `filter()`.
  * Use `with nogil` only when necessary, with comments.
  * `import cupy` should not call any CUDA API. This is a requirement to support multiprocessing (CUDA context cannot be initialized before forking).

Here are PEP8 recommendations we follow but not tested automatically:

* Do not use `\` for line continuation.
* Break lines before operators. (note: pep8 W504)

## NumPy/SciPy Compatibility

* Development releases (i.e., `master` branch) of CuPy will try to provide the API compatible with the latest released versions of NumPy/SciPy ("the upstream projects").
    * In this context, "API" includes the following:
         * Signatures of functions documented in the upstream projects
         * Resulting array format (shape and dtype), except for strides
         * Warnings
    * The same goes for feature removals: if some feature is removed from the upstream projects, the corresponding one will also be removed from CuPy.
        * If the upstream projects begin to raise `DeprecationWarning`, CuPy will follow that. However, when CuPy fails to do so, it will not place an extra deprecation period after the feature is finally removed from the upstream projects.
* Stable releases of CuPy will not follow API changes in the upstream projects, except for fixes needed to address bugs.
* Exceptions to the rules above (e.g., due to the technical limitation or performance considerations) should be documented in the [Difference between CuPy and NumPy](https://docs-cupy.chainer.org/en/latest/reference/difference.html).

For development branch (`master`), features not released yet (i.e., only in the development branch of the upstream projects) can be merged only if:
* the change does not break backward-compatibility
* the interface is unlikely to be changed until the release of the upstream projects
* the feature is marked as "experimental" in CuPy code until the release

## API

* Keyword-only arguments are preferred over positional in principle, because they're more tolerant to API change.
For example, it requires quite a burden to deprecate a positional argument. All of the succeeding arguments, if they were positional too, must be converted to keyword-only, which may affect unnecessarily large population of users.
Of course, there are cases positional arguments are more appropriate, but that may require some reasoning.
Note that it's easy to make keyword-only arguments to positional afterwards.

## Behavior

* By default, ordinary routine function calls (like `add`, `sum`, `linalg.inv`, `random.randint`, etc.) should not synchronize with the device. If synchronization is required to provide better usability such as exceptions, it should be enabled explicitly, for example by a thread-local configuration.