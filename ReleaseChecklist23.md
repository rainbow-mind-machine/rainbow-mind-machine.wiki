executive summary: stable release, emm and rmm only

major changes:

- move keymakers to respective libraries
- logging, quick integration with existing
- exception handling and information

test procedure:

- split up
- test out with test scripts
- clone on blackbeard
- stop container currently running on blackbeard
- start a branch in pod-bots
- run containers on blackbeard

when tests pass:

- if containers ok, stop pod-bots
- set up service
- test service

integration and release:

- on maya, integrate branch into release for rmm

new bot who dis:

- update apollo and integrate changes into pod-bots
- on maya, integrate changes into release of pod-bots
- on blackbeard, check out release of pod-bots
- run forever

bot maintenance:

- write and run follow flock script
- update flock lists
- update flock pages
