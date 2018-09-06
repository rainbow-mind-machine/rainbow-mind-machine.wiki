# Release Process Checklist for Rainbow Mind Machine Version 23


## Tests Checklist

The second step is to go through the build, run, and test process.

Test checklist:

- [X] Nose tests
    - [x] Does `python setup.py test` pass?
- [ ] Docker
    - [ ] Is the Dockerfile cloning the repo from the correct URL?
    - [ ] Can the Docker image be created from the script?
    - [ ] Does `python setup.py test` pass inside the container?
- [ ] Documentation
    - [ ] Does `mkdocs build` work?
    - [ ] Is updated documentation ready to deploy?

## Pre-Release Checklist

Pre-release checklist:

- [ ] Create a `prereleases/vXYZ` branch

- [ ] `setup.py` tasks:
    - [ ] Does `setup.py build` work without errors?
    - [ ] Does `setup.py install` work without errors?
    - [ ] Has the description in `setup.py` been defined and updated?
    - [ ] Have the requirements in `setup.py` been changed, and do they 
      match the requirements in `requirements.txt`?
    - [ ] Does this mind machine properly depend on the correct, new 
      version of boring mind machine?
    - [ ] Has the version number in `setup.py` been bumped?
- [ ] Documentation tasks:
    - [ ] Has the version number in the documentation (shield on 
      `docs/index.md` page) been updated?
    - [ ] Has Readme ben updated/quickstart instructions tested?
- [ ] Git tasks:
    - [ ] Is the submodule using HTTPS? (should not use SSH)
    - [ ] Have submodules been updated? 
    - [ ] `git submodule foreach git checkout master; git submodule foreach git pull origin master`
    - [ ] Does this release include any large files? Are they necessary?
      Can they be slimmed?
- [ ] Docker tasks:
    - [ ] Is the Dockerfile cloning the repo from the correct URL?
    - [ ] Can a simple (non-mind-machine) python-alpine Dockerfile
      install the requirements in `requirements.txt`?

## Release Checklist

- [ ] Create a release branch
- [ ] Create tags for new version, from release branch HEAD
- [ ] Test downloading and installing the release from Github in a virtual environment
- [ ] Build and upload distribution for PyPI
- [ ] Test downloading and installing the release from PyPI into a virtual environment
- [ ] Add new tag to build list for Dockerhub and trigger build
- [ ] Test downloading and running the new version container image from Dockerhub

