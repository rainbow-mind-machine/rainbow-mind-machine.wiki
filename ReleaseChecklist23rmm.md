# Release Process Checklist for Rainbow Mind Machine Version 23

**COMPLETED: 2018/09/08 14:29**

## Before You Release Checklist (Dev Branch)

Work on the `dev` branch to accomplish the following:

- [x] Does `setup.py build` work without errors?
- [x] Does `setup.py install` work without errors?
- [x] Does `python setup.py test` pass?
- [x] Does `mkdocs build` work?
- [x] Is documentation ready to deploy? (Skim)
    - [x] do the docs contain correct constructors? method calls?
    - TODO: streamline extraction of python code from mkdocs and running it as tests (pandoc filter)
    - TODO: add concrete examples in rmm shepherd docs
    - TODO: add concrete examples in rmm sheep docs
- [x] Has Readme been updated? are links all ok?
- [x] Have quick start instructions been tested?


## Pre-Release Checklist (Prereleases Branch)

- [x] Create a `prereleases/v23` branch
- [x] If changes made to `dev` branch since the prerelease branch was created, were those changes merged in using `git merge --no-ff dev`?

Docker:

- [x] Has Dockerfile been updated to use the correct prereleases branch?
- [x] Can the Docker container be created using the shell script?
- [x] Can a simple (non-mind-machine) python-alpine Dockerfile
  install the requirements in `requirements.txt`?
    - [x] TODO: add test install dockerfile
- [x] Does `python setup.py test` pass inside the container?
    - [x] TODO: add test rmm dockerfile

Git:

- [x] Before you switch submodules: have all relevant changes to `prereleases` been merged back into `dev`?
    - [x] see PR #61
- [x] Do the submodules in .gitmodules use HTTPS? (should not use SSH)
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
- [x] Test downloading and running the new version container image from Dockerhub `docker pull rainbowmindmachine/rainbowmindmachine:v23` (wait for newest version to propagate)

## Post-Release

- [x] Update `master` (stable) branch
- [x] Re-make and deploy documentation
