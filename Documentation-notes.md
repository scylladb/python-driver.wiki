**Table of Contents**

- [How to preview the docs locally](#how-to-preview-the-docs-locally)
  * [Requirements](#requirements)
  * [Activating a virtual environment](#activating-a-virtual-environment)
  * [Previewing the latest docs](#previewing-the-latest-docs)
  * [Preview multiple versions](#preview-multiple-versions)
- [How to configure GitHub Pages](#how-to-configure-github-pages)
  * [Requirements](#requirements-1)
  * [Enabling GitHub Pages deployment](#enabling-github-pages-deployment)
  * [Disabling GitHub Pages](#disabling-github-pages)
  * [Setting up a custom domain](#setting-up-a-custom-domain)
- [Adding multi version to a new driver](#adding-multi-version-to-a-new-driver)
  * [Build process](#build-process)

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
sphinx-multiversion docs/ docs/_build/dirhtml/
```
 
Then, open ``docs/_build/dirhtml/<version>/index.html`` with your preferred browser.


## How to configure GitHub Pages

The next instructions only have to be executed once per driver repository. Although they apply to the python-driver repo, the same procedure can be used with other driver documentation replacing ``python-driver`` per ``name-of-the-repo``.

### Requirements

To complete the process, you will need to be logged in as a GitHub user with Admin or Maintain repo permissions and access to the domain DNS configuration. If this is not the case, please ask the repo owner to [invite you as a collaborator](https://help.github.jp/enterprise/2.11/user/articles/inviting-collaborators-to-a-personal-repository/). 

### Enabling GitHub Pages deployment

Follow the next steps to enable GitHub Pages:

1. Merge the Pull-Request that enables the GitHub Actions scripts. In the case of this repository, this is [python-driver#10](https://github.com/scylladb/python-driver/pull/10)
2. Wait until the build completes. You can see the progress under the [Actions](https://github.com/scylladb/python-driver/actions) tab.
3. Open the repository [Settings](https://github.com/scylladb/python-driver/settings), and scroll down to the "GitHub Pages" section.
4. Select source "master branch" and then select again source "gh-pages branch". This step is required the first time to let GitHub know that we have changed the ``gh-pages`` configuration.
5. Wait a couple of minutes, it might take a while until GitHub applies the changes. If everything goes well 🤞, you will see the docs published under https://scylladb.github.io/python-driver/

### Disabling GitHub Pages

If you want to disable the docs deployment temporarily, please refer to [this documentation](https://help.github.com/en/github/working-with-github-pages/unpublishing-a-github-pages-site#unpublishing-a-project-site).

### Setting up a custom domain

Follow the next steps to set up a custom domain:

1. Open the repository [Settings](https://github.com/scylladb/python-driver/settings), and scroll down to the "GitHub Pages" section.
2. Add the desired domain name. My recommendation would be to go with ``python-driver.scylladb.com``.
3. In your domain DNS configuration, create a new CNAME record that points ``python-driver.scylladb.com`` to ``scylladb.github.io``.
4. Once the DNS changes propagate (<24 h), you should be able to access the docs from [python-driver.scylladb.com](https://python-driver.scylladb.com).

## Adding multi version to a new driver

The python-driver uses the open-source extension [sphinx-multiversion](https://holzhaus.github.io/sphinx-multiversion/master/index.html) combined with [GitHub Actions](https://github.com/scylladb/python-driver/blob/master/.github/workflows/pages.yml) to generate docs for multiple versions. The extension requires sphinx >= 2.1.

The theme ``sphinx-scylladb-theme``, which is a dependency of the project, defines how the dropdown is shown when the theme supports multiversion is styled, sharing the same UI between all the ScyllaDB documentation projects.

To add multi version to a Sphinx project, follow the next instructions:

1. Add ``sphinx-multiversion`` and ``sphinx-scylladb-theme`` as a requirement to poetry or requirements.txt file. [Example](https://github.com/scylladb/python-driver/blob/48da9720480a0ad544eeac10d5e29a5279b86115/docs/docs-requirements.txt)
2. List ``sphinx-multiversion`` and ``sphinx-scylladb-theme``as an extension in``conf.py``. [Example](https://github.com/scylladb/python-driver/blob/48da9720480a0ad544eeac10d5e29a5279b86115/docs/conf.py#L29)
3. Configure the extension in ``conf.py``. [Example](https://github.com/scylladb/python-driver/blob/48da9720480a0ad544eeac10d5e29a5279b86115/docs/conf.py#L230-L240). To know more about each configurable parameter, refer to [sphinx-multiversion](https://holzhaus.github.io/sphinx-multiversion/master/configuration.html) documentation.  
4. Adapt the GitHub Actions script to call the command to execute ``sphinx-multiversion docs/ docs/_build/dirhtml/`` every time there is a new commit. [Example](https://github.com/scylladb/python-driver/actions)

### Build process

Every time the ``master`` branch receives new commits, the pipeline rebuilds and publishes the docs to GitHub Pages every version tagged that matches the regular expression ``r'^\d+\.\d+\.\d+$'`` (e.g. 1.0.0).

Moreover, the script also builds the contents of the latest master branch, so that the users can review what is going to be introduced in the subsequent release.

With ±50 tags, the build pipeline takes around 7 minutes to process.