# Requirements
bee versions before 0.36.0 use [git lfs](https://git-lfs.github.com). Please make sure that you have git lfs installed.

bee ist tested on modern Bash and won't run on old versions like Bash 3.2

# Install

The easiest way to install bee is to run this command. This will install bee to `/usr/local/bin/bee`
```
$ bash -c "$(curl -fsSL https://raw.githubusercontent.com/sschmid/bee/master/install)"
```

You can also install multiple versions of bee to different locations
```
$ git clone https://github.com/sschmid/bee.git
```

# Update

This will update bee to the latest version
```
$ bee update
```

# Install a specific bee version

You can install a specific bee version and specify a custom .beerc which can be very useful in a temporary CI job on a machine without bee installed
```
$ bash -c "tag=<tag>;$(curl -fsSL https://raw.githubusercontent.com/sschmid/bee/master/get)"
$ export BEE_RC=.beerc
```
