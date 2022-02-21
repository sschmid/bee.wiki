# Continuous Integration

bee is a perfect match for continuous integration tools such as [GitHub Actions](https://github.com/features/actions), [Jenkins](https://jenkins.io), [Travis CI](https://travis-ci.org) or [TeamCity](https://www.jetbrains.com/teamcity/). Create and evolve your bee build scripts locally and use the very same build pipeline on your build server.

```sh
bee myproject distribute
```

# Security

To avoid having private keys or access tokens in your VCS consider using [GitHub Encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets), [Jenkins secrets](https://www.jenkins.io/doc/developer/security/secrets/) or similar.

# Example

This is the `.travis.yml` from [Entitas](https://github.com/sschmid/Entitas-CSharp) which is using bee to automatically run unit tests using [Travis CI](https://travis-ci.org)
- [Entitas - .travis.yml](https://github.com/sschmid/Entitas-CSharp/blob/develop/.travis.yml)

If your builds always start with a clean machine or instance, simply install bee before running any commands:

```
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/sschmid/bee/master/install)"
bee myproject distribute
```
