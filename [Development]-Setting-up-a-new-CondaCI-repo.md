1. Create a repo called `conda-PACKAGENAME`
2. Copy the contents from an existing package, say `conda-dlib`
3. Set the PYTHON_VERSION as needed in `appveyor.yml` and `.travis.yml`
4. Fill in the correct `meta.yaml` etc in the `conda` directory
5. Go to ci.appveyor.com and add the project
6. Go to travis-ci.org and add the project
7. Go to the project settings for travis and add an env variable called BINSTAR_KEY with the unencrypted key
8. ssh into the jenkins box and `cd /Users/jenkins/git/templates && ipython notebook`
9. Tunnel the port `ssh -NfL localhost:7777:localhost:8888 jenkins` and go to localhost:7777
10. Add the new name to the tuples at the top
11. Re-run the whole script
12. Go to jenkins.menpo.org, global config, and reregister the github hooks.
13. Commit and push! :) 