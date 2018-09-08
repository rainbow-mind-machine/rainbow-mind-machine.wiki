
## Before You Release Checklist (Dev Branch)

Work on the `dev` branch to accomplish the following:

- [ ] Does `setup.py build` work without errors?
- [ ] Does `setup.py install` work without errors?
- [ ] Does `python setup.py test` pass?
- [ ] Does `mkdocs build` work?
- [ ] Is documentation ready to deploy? (Skim)
- [ ] Has Readme been updated/quick start instructions tested?


## Pre-Release Checklist (Prereleases Branch)

- [ ] Create a `prereleases/vXYZ` branch

Docker:

- [ ] Has Dockerfile been updated to use the correct prereleases branch?
- [ ] Can the Docker container be created using the shell script?
- [ ] Can a simple (non-mind-machine) python-alpine Dockerfile
  install the requirements in `requirements.txt`? (Test Dockerfile)
- [ ] Does `python setup.py test` pass inside the container?

Git:

- [ ] Is the submodule using HTTPS? (should not use SSH)
- [ ] Have submodules been updated? 
- [ ] `git submodule foreach git checkout master; git submodule foreach git pull origin master`
- [ ] If this release includes large files, can they be slimmed?

## STOP: Complete the pre-release checklist for all mind machines before proceeding

## Release Checklist (Releases Branch)

- [ ] Create a release branch
- [ ] Create tags for new version, from release branch HEAD
- [ ] Push tags
- [ ] Test downloading and installing the release from Github in a virtual environment
- [ ] Build and upload distribution for PyPI
- [ ] Test downloading and installing the release from PyPI into a virtual environment
- [ ] Add new tag to build list for Dockerhub and trigger build
- [ ] Test downloading and running the new version container image from Dockerhub `docker pull rainbowmindmachine/rainbowmindmachine:vXYZ`

## Post-Release

- [ ] Update `master` (stable) branch
- [ ] Re-make and deploy documentation