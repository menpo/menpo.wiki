In order to deploy a new version of **menpo**, we need to perform a number of house keeping steps.

Note that in order to build the website you will need the following dependencies resolved

    >> pip install markdown docopt sphinx

  1. Make sure that the release branch has been finalised
    - This includes bumping the version number in ``setup.py``
    - The version number should follow the semantic versioning system
  2. Merge the release in to master
  3. Create a new **menpo** release [here](https://github.com/menpo/menpo/releases/new)
    - Here we are creating a new tag that will become master
    - The tag name should be as follows ``vMAJOR.MINOR.PATCH`` after the semantic version in the ``setup.py``
  4. Upload the new package version to PyPi: ``python setup.py sdist upload``
  5. Update the [conda build recipe](https://github.com/menpo/conda-recipes)
    - Bump the version number
    - Re-build the recipe and upload to binstar (on both Windows 32 and 64): ``conda build menpo``
  6. Create a new **menpo-notebooks** release [here](https://github.com/menpo/menpo-notebooks/releases/new)
    - The tag name should match the menpo tag name
  7. Update the submodules in [website](https://github.com/menpo/website) to point to the new tags for menpo and menpo-notebooks
    - Run ``make`` in the website repo root to rebuild the website
    - Check the website locally
      - Run ``python -m SimpleHTTPServer`` inside the ``static_website_output`` folder
      - Navigate to [localhost](http://localhost:8000)
      - Check new notebooks and new documentation have been generated with the new tag name
  8. Commit the new changes and push the ``static_website_output`` to upload the website.
  9. **Celebrate your new release**