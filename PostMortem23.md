The post-mortem of things we forgot or missed during the release process.

## Round 1: things noticed immediately

- Shield version update in readme (updated in index) (bmm 23)
- API keys file name in tests (emm 23)

Neither are mission-critical (second one might be, arguably, but passes tests...???), so no need to fuss about updating the pypi binary.

## Round 2: things noticed when using in the wild

- SocialSheep was missing an import logging statement (didn't see that because never actually ran a SocialSheep bot with publish = False)
    - [x] actually fake-run the apollo bot (Queneau)
    - [x] actually fake-run the ginsberg bot (Poem)
    - [x] actually fake-run the milton bot (Poem)

- Apollo Bot:
    - found a problem with missing `import logging` statements
- Ginsberg Bot:
    - found more missing `import logging` statements
    - found problems with how filenames were being stored before (??) in json keys, had to fix
- Milton Bot:
    - print message wtf. "tweeting X. did not tweet X. Finished tweeting X."


## Amendments to Release Process

How do we amend the process?

- Number 1 problem: we did not test each real bot.
    - no sheep tests
    - no examples were run
    - too quick to release, this has also been a problem in past

- to fake-run before cutting a release:
    - clone a copy of rmm inside the bot directory
    - create a virtualenv inside the bot directory
    - build rmm from whatever branch you need
    - switch to bot directory and run it
