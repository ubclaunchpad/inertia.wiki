The daemon component of Inertia can be updated separately from the CLI component. Because of this, minor bug fixes and such can be released using the same tag as before if compatibility is not affected. This wiki page documents these patches.

A tagged Inertia CLI (ie `v0.1.0`) will work with any daemon image with the same version number. To update your daemon, simple run:

```bash
$> inertia $REMOTE init
```

The daemon's DockerHub repository can be found [here](https://hub.docker.com/r/ubclaunchpad/inertia/).

## v0.3.0

**April 28th, 2018** - Initial release

## v0.2.0

**April 18th, 2018** - Disabled Inertia Web scaffold

**April 15th, 2018** - Initial release

## v0.1.1

**March 17th, 2018** - Initial release

## v0.1.0

**March 10th, 2018** - Critical fixes to continuous deployment and branch switching

**March 6th, 2018** - Initial release