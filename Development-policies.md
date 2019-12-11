## API

* Keyword-only arguments are preferred over positional in principle, because they're more tolerant to API change.
For example, it requires quite a burden to deprecate a positional argument. All of the succeeding arguments, if they were positional too, must be converted to keyword-only, which may affect unnecessarily large population of users.
Of course there are cases positional arguments are more appropriate, but that may require some reasoning.
Note that it's easy to make keyword-only arguments to positional afterwards. 

## Behavior

* By default, ordinary routine function calls (like `add`, `sum`, `linalg.inv`, `random.randint`, etc.) should not synchronize with the device. If synchronization is required to provide better usability such as exceptions, it should be enabled explicitly, for example by a thread-local configuration.

* CuPy functions do not assure compatibility of strides with NumPy.

## Coding practice

* Use `with nogil` only when necessary, with comments.
