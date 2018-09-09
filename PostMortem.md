Things we forgot and noticed in short order:

- Shield version update in readme (updated in index) (bmm 23)
- API keys file name in tests (emm 23)

Neither are mission-critical (second one might be, arguably, but passes tests...???), so no need to fuss about updating the pypi binary.

Other things we forgot:

- SocialSheep was missing an import logging statement (didn't see that because never actually ran a SocialSheep bot with publish = False)
    - [x] actually fake-run the apollo bot (Queneau)
    - [ ] actually fake-run the ginsberg bot (Poem)
    - [ ] actually fake-run the milton bot (Poem)
