blackbeard:

- [x] we should revisit AWS here.

bluebeard setup:

- [x] create digital ocean droplet
- [x] redeploy pod-webhooks
- [x] start pages pod
- [x] gitea scripts - parse a list of repos and set up gh-pages at `/www` for them
- [x] update d-nginx-charlesreid1 to point at new server
- [x] get captain hook pod running
- [x] test captain hook bot pod

immediate bot maintenance:

- [x] update apollo to v23
- [x] test apollo with v23
- [x] update ginsberg to v23
- [x] test ginsberg with v23
- [x] update milton to v23
- [x] test milton with v23
- [x] update tripos bot
- [x] test tripos bot

apollo bots:

- [x] create apollo 14 key
- [x] move apollo 14 data into data dir

pod-bots on bluebear:

- [x] update submodules in pod-bots
- [x] clone pod-bots on bluebear
- [x] copy keys from maya/blackbeard to bluebear

before you run the pods:

- [x] review hotfixes
- [x] bump version number in setup.py
- [x] bump version number in readme shield
- [x] bump version number in index shield
- [x] tag new release (v23.1)
- [x] release new pypi version

shim things in:

- [x] dockerfile update to correct branch (releases/v23)
- [x] bump versions again, since Dockerfile needs to be correct
- [x] versions bump in setup.py, Readme.md, docs/index.md
- [x] new tags
- [x] push tags

dockerhub:

- ooooookay, wait forever for the dockerhub build system
- [x] update docker et al to point to correct branch
- [x] trigger new dockerhub build

ok now run the pods:

- [x] update docker-compose and Dockerfiles to point to correct tag
- [x] get new pod built on bluebear
- [x] get new pod running on bluebear (publish = False)

logging:

- [x] lots of log spew. how do we contain this? (json-file logger added to each container.)

file not found problem:

- [x] apollo data files can't be found?? they're absolute. but still, they're _correct_. (just made them relative)

bluebear fixes to bots, last minute:

- [ ] make changes inside submodule
- [ ] commit changes
- [ ] remake container with `docker-compose build --no-cache`
- [ ] run container
- [ ] swapping back and forth between publish/no publish. should have done no publish to begin with, and inspected containers one at a time. send logs to json file, use docker logs to inspect each container.

longer term maintenance and writeups:

- [ ] rainbowmindmachine.github.io writeup blog post with mkdocs plz
- [ ] apollo scraping writeup
- [ ] standalone sheep
- [ ] retiring from twitter

alternatives to twitter:

- [ ] why I'm dumping twitter
- [ ] microblog service on local page
- [ ] fuck the new mind machine, fuck twitter, fuck all of it
