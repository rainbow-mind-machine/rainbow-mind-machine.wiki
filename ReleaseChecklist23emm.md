# Release Process Checklist for Embarcadero Mind Machine Version 23

**COMPLETED: 2018/09/08 14:30**

## Before You Release Checklist (Dev Branch)

Work on the `dev` branch to accomplish the following:

- [x] Does `setup.py build` work without errors?
- [x] Does `setup.py install` work without errors?
- [x] Does `python setup.py test` pass?
- [x] Does `mkdocs build` work?
- [x] Is documentation ready to deploy? (Skim)
- [x] Has Readme been updated?
- [x] Have quick start instructions tested?


## Pre-Release Checklist (Prereleases Branch)

- [x] Create a `prereleases/vXYZ` branch

Docker:

- [x] Has Dockerfile been updated to use the correct prereleases branch?
- [x] Can the Docker container be created using the shell script?
- [x] Can a simple (non-mind-machine) python-alpine Dockerfile
  install the requirements in `requirements.txt`? (Test Dockerfile)
- [x] Does `python setup.py test` pass inside the container?

Git:

- [x] Is the submodule using HTTPS? (should not use SSH)
- [x] Have submodules been updated? 
- [x] `git submodule foreach git checkout master; git submodule foreach git pull origin master`
- [x] If this release includes large files, can they be slimmed?

## STOP: Complete the pre-release checklist for all mind machines before proceeding

## Release Checklist (Releases Branch)

- [x] Create a release branch
- [x] Create tags for new version, from release branch HEAD
- [x] Test downloading and installing the release from Github in a virtual environment
- [x] Pin version of boring mind machine in setup.py
- [x] Build and upload distribution for PyPI
- [x] Test downloading and installing the release from PyPI into a virtual environment (wait for newest version of boring mind machine to propagate)
- [x] Add new tag to build list for Dockerhub and trigger build
- [x] Test downloading and running the new version container image from Dockerhub `docker pull rainbowmindmachine/embarcaderomindmachine:v23` (wait for newest version to propagate)

## Post-Release

- [x] Update `master` (stable) branch
- [x] Re-make and deploy documentation
