**Table of Contents**

- [How to preview the docs locally](#how-to-preview-the-docs-locally)
  * [Requirements](#requirements)
  * [Activating a virtual environment](#activating-a-virtual-environment)
  * [Previewing the latest docs](#previewing-the-latest-docs)
  * [Preview multiple versions](#preview-multiple-versions)

## How to preview the docs locally

The ``docs`` folder contains the documentation associated with the python-driver.

### Requirements

To build and preview the project locally, you will need to install the following software:

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Python 3.7](https://www.python.org/downloads/)
- [Pip](https://pypi.org/project/pip/)

### Activating a virtual environment

This step is not strictly required, but it's highly recommended to use a brand new Python environment to avoid dependency conflicts with other projects.

```
pip install --user virtualenv
python3 -m virtualenv venv
source venv/bin/activate
```

### Previewing the latest docs

```
cd docs
make preview
```

**NOTE:** The "make preview" script might request you to install some extra dependencies manually. For example, for Ubuntu the script will require ``sudo apt-get install libev4 libev-dev build-essential python-dev``.The installation of these requirements has been kept detached from the main setup script because they depend on the OS chosen.

### Preview multiple versions

Build docs for all the versions.

```
cd docs
make multiversion
```
 
Then, open ``docs/_build/dirhtml/<version>/index.html`` with your preferred browser.

**NOTE:** If you only can see docs generated for the master branch, try to run ``git fetch --tags`` to download the latest tags from remote.