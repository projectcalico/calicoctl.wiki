Docker experimental builds (provided by Docker) sometimes contain regressions and they don't archive off previous releases. If the current "official" build isn't working, then a known good build can be obtained from the link below.

Get it from here
* https://transfer.sh/VQCFf/docker

It contains the latest Docker master branch with the following changes.
* Revert: "Add cgroup bind mount by default" (https://github.com/docker/docker/pull/14575)
* Separate plugin sockets and specs. (https://github.com/docker/docker/pull/13951)

It's built from the master branch of this fork
* https://github.com/Metaswitch/docker

The `--plugin-dir` option will need to be passed to calicoctl, e.g. 
```
sudo calicoctl node --ip=10.0.2.15 --plugin-dir=/run/docker/plugins
```

The --plugin-dir feature isn't in the 0.5.0 release, but a binary can be downloaded from https://circle-artifacts.com/gh/Metaswitch/calico-docker/1231/artifacts/0/home/ubuntu/calico-docker/dist/calicoctl