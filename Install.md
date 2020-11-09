# Setup tfaip for development
## Prerequisites
You need the following on your system:
* `python3.7-dev` or later (`apt install python3.7 python3.7-dev`, if not available in your distribution, 
  use the [`deadsnakes`](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa) repo for ubuntu based distros)
* (optional) cuda/cudnn libs for GPU support

## Setup the venv and install
`<python>` should be `python3.7` or later (check `<python> --version` before)
```
virtualenv -p <python> PATH_TO_VENV
source PATH_TO_VENV/bin/activate
pip install --use-feature=2020-resolver <path_to:tf2_aip>
```
Developing tfaip?

Use `pip install --use-feature=2020-resolver -e <path_to:tf2_aip>` to link the source, so that changes propagate 
to the venv without reinstalling.

When `pip` pip-version is >20.3 the additional flag `--use-feature=2020-resolver` can be skipped (it is the default)

