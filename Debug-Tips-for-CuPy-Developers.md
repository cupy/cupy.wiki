See also: https://docs.cupy.dev/en/latest/contribution.html#tips-for-developers

### Checking CuPy Library Preloading Behavior

```py
$ pip install -e . -vvv

$ mkdir cupy/.data

$ cat << '_EOF_' > cupy/.data/_wheel.json
{
    "cuda": "11.0",
    "packaging": "pip",
    "cudnn": {
        "version": "8.1.1",
        "filename": "libcudnn.so.8.1.1"
    },
    "cutensor": {
        "version": "1.2.2",
        "filename": "libcutensor.so.1.2.2"
    },
    "nccl": {
        "version": "2.8.4",
        "filename": "libnccl.so.2.8.4"
    }
}
_EOF_

$ python
>>> import cupy
>>> print(cupy._environment._get_preload_logs())
CuPy wheel package built for CUDA 11.0
CuPy CUDA library directory: /home/maehashi/.cupy/cuda_lib
Looking for cudnn version 8.1.1 (libcudnn.so.8.1.1)
File libcudnn.so.8.1.1 could not be found
Trying to load libcudnn.so.8.1.1 from default search path
Library cudnn could not be preloaded: libcudnn.so.8.1.1: cannot open shared object file: No such file or directory
Not preloading cutensor

```