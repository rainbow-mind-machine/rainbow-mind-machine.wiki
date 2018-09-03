# Release Process Checklist for Boring Mind Machine Version 23

## Pre-Release Checklist

Pre-release checklist:

- [x] Create a `prereleases/vXYZ` branch

- [x] `setup.py` tasks:
    - [x] Does `setup.py build` work without errors?
    - [x] Does `setup.py install` work without errors?
    - [x] Has the description in `setup.py` been defined and updated?
    - [x] Have the requirements in `setup.py` been changed, and do they 
      match the requirements in `requirements.txt`?
    - <s>Does this mind machine properly depend on the correct, new 
      version of boring mind machine?</s> (does not apply)
    - [x] Has the version number in `setup.py` been bumped?
- [x] Documentation tasks:
    - [x] Has the version number in the documentation (shield on 
      `docs/index.md` page) been updated?
    - [x] Has Readme been updated/quickstart instructions tested?
- [x] Git tasks:
    - [x] Have submodules been updated? 
    - [x] `git submodule foreach git checkout master; git submodule foreach git pull origin master`
    - [x] Does this release include any large files? Are they necessary?
      Can they be slimmed?
- [x] Docker tasks:
    - [x] Is the Dockerfile cloning the repo from the correct URL?
    - [ ] Is the Dockerfile cloning the repo from the correct branch?
    - [ ] Can a simple (non-mind-machine) python-alpine Dockerfile
      install the requirements in `requirements.txt`? (NEEDS SCRIPT)

## Tests Checklist

The second step is to go through the build, run, and test process.

Test checklist:

- [x] Nose tests
    - [x] Does `python setup.py test` pass?
- [ ] Docker
    - [x] Can the Docker container be created using the shell script?
    - [ ] Does `python setup.py test` pass inside the container?
    - [x] Is the Dockerfile cloning the repo from the correct URL?
    - [ ] Is the Dockerfile cloning the repo from the correct branch?
- [ ] Documentation
    - [ ] Does `mkdocs build` work?
    - [ ] Is updated documentation ready to deploy?

## Release Checklist

- [ ] Create a release branch
- [ ] Before you create a tag: is the Dockerfile cloning the repo from the correct URL and branch?
- [ ] Before you create a tag: have git submodules been switched to HTTPS? (submodules should not use SSH for release)
- [ ] Create tags for new version, from release branch HEAD
- [ ] Test downloading and installing the release from Github in a virtual environment
- [ ] Build and upload distribution for PyPI
- [ ] Test downloading and installing the release from PyPI into a virtual environment
- [ ] Add new tag to build list for Dockerhub and trigger build
- [ ] Test downloading and running the new version container image from Dockerhub

