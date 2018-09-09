The post-mortem of things we forgot or missed during the release process.

## Round 1: things noticed immediately

- Shield version update in readme (updated in index) (bmm 23)
- API keys file name in tests (emm 23)

Neither are mission-critical (second one might be, arguably, but passes tests...???), so no need to fuss about updating the pypi binary.

## Round 2: things noticed when using in the wild

- SocialSheep was missing an import logging statement (didn't see that because never actually ran a SocialSheep bot with publish = False)
    - [x] actually fake-run the apollo bot (Queneau)
        - 
    - [x] actually fake-run the ginsberg bot (Poem)
    - [x] actually fake-run the milton bot (Poem)


How do we amend the process?

the real problem here was, **we did not test each real bot. we did not have sheep tests. we were too quick to release before testing.**

this has drawn out the whole process of fixing this library, keep "fixing" the library in the abstract without having a way of testing any of the changes, then everything is constantly moving out from under my own feet, because of my own changes......

- to fake-run before cutting a release:
    - clone a copy of rmm inside the bot directory
    - create a virtualenv inside the bot directory
    - build rmm from whatever branch you need
    - switch to bot directory and run it
