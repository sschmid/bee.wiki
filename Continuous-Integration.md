# Continuous Integration

bee is a perfect match for continuous integration tools such as [Jenkins](https://jenkins.io), [Travis CI](https://travis-ci.org) or [TeamCity](https://www.jetbrains.com/teamcity/). Create and evolve your bee build scripts locally and use the very same build pipeline on your build server.

```sh
$ bee myproject::distribute
```

# Security

To avoid having private keys or access tokens in your VCS consider saving sensible data on the build server and source in your `bee.sh`. `bee.sh` will be checked into your VCS while `my_project.sh` is not shared but stored locally.

bee.sh
```sh
source "${HOME}/.bee/my_project.sh"
```

my_project.sh
```
#!/usr/bin/env bash

# android
ANDROID_ADB="${HOME}/Library/Android/sdk/platform-tools/adb"

# ios
IOS_USER="my@mail.com"
IOS_PASSWORD="abc123"
ALTOOL="/Applications/Xcode.app/Contents/Applications/Application Loader.app/Contents/Frameworks/ITunesSoftwareService.framework/Support/altool"

# slack
SLACK_WEBHOOK_URL="https://hooks.slack.com/services/abc123

# unity
UNITY="/Applications/Unity/Hub/Editor/2019.2.5f1/Unity.app/Contents/MacOS/Unity"
UNITY_SERIAL="AB-CDEF-GHIJ-KLMN-OPQRS-TUVW"
UNITY_USER="user@company.com"
UNITY_PASSWORD="password"
```

# Example

This is the `.travis.yml` from [Entitas](https://github.com/sschmid/Entitas-CSharp) which is using bee to automatically run unit tests using [Travis CI](https://travis-ci.org)
- [Entitas - .travis.yml](https://github.com/sschmid/Entitas-CSharp/blob/develop/.travis.yml)

If your builds always start with a clean machine or instance, simply install bee before running any commands:

```
$ sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/sschmid/bee/master/install)"
$ bee myproject::distribute
```