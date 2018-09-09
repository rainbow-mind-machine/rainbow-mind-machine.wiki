You went through the release process checklist, got everything ready, packaged it up, shipped it off - and then you found a bug that could break the whole thing. How to fix?

## Creating Hotfix(es)

- [ ] Create hotfix branch(es)
- [ ] Make modifications to core code to fix the bug

## Testing Hotfix

- [ ] Run setup.py build/install/test (smoke test) locally
- [ ] Push changes to remote
- [ ] (Wherever the code was breaking:) Clone from remote, check out hotfix branch, build with virtualenv, run the code again, test fix

## Wait For A Bit

- You will probably find more bugs.
- When you have accumulated 1 or more hotfixes that are ready to go:
- RUN THROUGH RELEASE PROCESS: python build/install, test docker containers, once-over with documentation, etc

## Deploying Hotfix

- [ ] Increment version number in setup.py
- [ ] Tag new version number
- [ ] Push --tags everywhere
- [ ] Clone repo, check out tag, test in virtualenv
- [ ] Build bin and upload to PyPI
- [ ] test new pypi





