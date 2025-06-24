See also: https://docs.cupy.dev/en/latest/contribution.html#tips-for-developers

### Checking CuPy Library Preloading Behavior

```sh
pip install --no-build-isolation -e . -v
mkdir -p cupy/.data
python cupyx/tools/_generate_wheel_metadata.py --cuda 12.x --target Linux:x86_64 --library nccl > cupy/.data/_wheel.json
```

```console
$ export CUPY_DEBUG_LIBRARY_LOAD=1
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

### Testing FlexCI Dispatcher

Use the example payload:

```json
{
    "action": "created",
    "comment": {
        "body": "/test head",
        "author_association": "MEMBER"
    },
    "repository": {
        "full_name": "your_gh_account/cupy"
    },
    "issue": {
        "number": 1
    }
}
```

```console
$ export GITHUB_TOKEN=<your PAT>
$ export FLEXCI_WEBHOOK_SECRET=XXX
$ .github/workflows/flexci_dispatcher.py --event issue_comment --webhook payload.json --projects .pfnci/config.tags.json
```