In order to deploy a new version of **menpo**, we need to perform a number of house keeping steps.

Note that in order to build the website you will need the some extra dependences installed:

    >> pip install -r ./docs/requirements.txt

#### A. Make sure `master` is bug free and fit for release
Versioneer will handle properly versioning the project, so we just need to ensure the master branch is clean and then tag it.

Check `.travis.yml` and `appveyor.yml` - ensure the following lines are commented out:

**.travis.yml**
```yml
# The following should be commented out for releases and left in for dev
# -conda config --add channels $BINSTAR_USER/channel/master
```

**appveyor.yml**
```yml
# The following should be commented out for releases and left in for dev
# - cmd: C:\\Miniconda\\Scripts\\conda config --add channels %BINSTAR_USER%/channel/master
```

These need to be removed to ensure that the conda builds are only built against clean other menpo packages. If you have to comment this out, commit to master and wait for a full travis/appveyor build to successfully complete.

#### B. Make the release

You now have the code ready, and it's just a case of making the release.

1. Create a new **menpo** release [here](https://github.com/menpo/menpo/releases/new)
  - Here we are creating a new tag that will become master
  - The tag name should be as follows ``vMAJOR.MINOR.PATCH`` after the semantic versioning system
2. Upload the new package version to PyPi: ``python setup.py sdist upload``
3. Update the [conda build recipe](https://github.com/menpo/conda-recipes)
  - Bump the version number
  - Re-build the recipe and upload to binstar (on both Windows 32 and 64): ``conda build menpo``
4. Create a new **menpo-notebooks** release [here](https://github.com/menpo/menpo-notebooks/releases/new)
    - The tag name should match the menpo tag name
5. Update the submodules in [website](https://github.com/menpo/website) to point to the new tags for menpo and menpo-notebooks
    - Run ``make`` in the website repo root to rebuild the website
    - Check the website locally
      - Run ``python -m SimpleHTTPServer`` inside the ``static_website_output`` folder
      - Navigate to [localhost](http://localhost:8000)
      - Check new notebooks and new documentation have been generated with the new tag name
6. Commit the new changes and push the ``static_website_output`` to upload the website.
7. **Celebrate your new release**