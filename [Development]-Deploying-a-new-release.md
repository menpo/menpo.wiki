## I. Pre-release checklist

Before making a new release, run through this checklist:

#### `conda/meta.yaml`
- Are any dependencies missing?
- In general dependencies should be locked down to all minor changes but not major changes. As an example `scipy 0.15.*` will take the latest release possible of the 0.15 branch. We don't want to just take scipy 0.16 when it comes out as (by definition) it contains breaking changes that we need to evaluate. Ensure all dependencies are expressed with this level of specificity.
- Our dependencies may have made new releases - do we want to bump to the new version? If so is there a conda build for it on all our supported platforms? Make a PR with the dependencies increased and check all our CI tests pass.

#### `setup.py`
- For all the above changes to meta.yaml ensure the exact same depenendencies are expressed in `setup.py`.


## II. Release checklist

[versioneer](https://github.com/warner/python-versioneer) will handle properly versioning the project, so we just need to ensure the master branch is bug free and then tag it.

1. Create a new **menpo** release [here](https://github.com/menpo/menpo/releases/new)
  - Here we are creating a new tag that will be added to the current top of the master branch
  - The tag name should be of the form ``vMAJOR.MINOR.PATCH`` after the semantic versioning system
  - In many cases, the previous tag will be of the form `vMAJOR.MINOR.PATCH.dev0`. See the [versioning guide](https://github.com/menpo/menpo/wiki/%5BDevelopment%5D-Versioning-across-the-Menpo-Project) for more information about our versioning strategy.
  - Making this release will trigger builds on AppVeyor and Travis that will generate binstar binaries for all our supported platforms. Once these builds finish `conda install -c menpo menpo` will provide the new binaries.
2. Upload the new package version to PyPi: ``python setup.py sdist upload``
3. Create a new **menpo-notebooks** release [here](https://github.com/menpo/menpo-notebooks/releases/new)
    - The tag name should match the menpo tag name

## III. Updating menpo3d, menpodetect, and menpofit

If this is only a minor release of menpo (e.g. a bugfix) then there may be no need to make a new release of our subprojects. If it's a more major change you will probably also want to make new releases for menpo3d, menpodetect and menpofit. For each project, follow the same process as outlined here. 

One thing to be especially careful of is ensuring the dependency on menpo is correctly specified. Some care needs to be taken that Travis/AppVeyor will correctly depend on the new release of Menpo - if for instance a new commit to `menpo/master` is built before the builds of the sub-projects are completed, this build will be prefered over the official release. You may need to force the issue by hiding the master channel from Travis and AppVeyor temporarily while the release build is made - to do so ensure the following lines are commented out of the CI configuration files:

**.travis.yml**
```yml
# -conda config --add channels $BINSTAR_USER/channel/master
```

**appveyor.yml**
```yml
# - cmd: C:\\Miniconda\\Scripts\\conda config --add channels %BINSTAR_USER%/channel/master
```
If you do this, **make sure to restore the master channel immediately following the release of the subproject in a commit to master**, otherwise development versions of menpo3d menpofit and menpodetect will be forced to depend on the last official release, which is often not appropriate during development.



4. Update the submodules in [website](https://github.com/menpo/website) to point to the new tags for `menpo` and `menpo-notebooks`
    - Run ``make`` in the website repo root to rebuild the website
    - Check the website locally
      - Run ``python -m SimpleHTTPServer`` inside the ``static_website_output`` folder
      - Navigate to [localhost](http://localhost:8000)
      - Check new notebooks and new documentation have been generated with the new tag name
5. Commit the new changes and push the ``static_website_output`` to upload the website.
6. **Celebrate your new release**

will vend the new binaries. However, we also mark the release with a github release.


### Building the website

Note that in order to build the website you will need the some extra dependences installed:

    >> pip install -r ./docs/requirements.txt