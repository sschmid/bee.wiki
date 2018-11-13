# Contribute Plugins

You can read general information about contributing to bee in [CONTRIBUTING.md](https://github.com/sschmid/bee/blob/master/CONTRIBUTING.md)


# Conventions

Name your plugin something simple, e.g. `sample`.

1. Create a new folder with your plugin name within the plugins folder.
2. Start every plugin with `#!/usr/bin/env bash` followed by your GitHub username and a short description highlighting the main functionality.
3. Implement the `_new` function by prepending your plugin name, e.g. `sample::_new`.
This function must echo the plugin name followed by all its dependencies and all required variables with
reasonable default values. Variables should be all uppercase and start with the plugin name, e.g. `SAMPLE_MESSAGE `
4. Add commands. Commands are functions that start with the plugin name, e.g. `sample::doSth`.
Functions that don't start with the plugin prefix will not be listed when running `bee commands` but can be used as helper functions.
5. If your plugin requires additional files, please create a `templates` folder and provide sample files
6. Add a README.md with these sections:
    - List of commands with explanations
    - List of bee dependencies and 3rd party dependencies
    - Examples

See existing readme for reference:
- https://github.com/sschmid/bee/tree/master/plugins/utils
- https://github.com/sschmid/bee/tree/master/plugins/ios
- https://github.com/sschmid/bee/tree/master/plugins/doxygen


# Sample plugin

```
#!/usr/bin/env bash
#
# Author @yourGitHubUsername
# Description

sample::_new() {
  echo '# sample => version
SAMPLE_MESSAGE="It works!"'
}

sample::doSth() {
  log_func
  log_strong "${SAMPLE_MESSAGE}"
  version::write "0.1.0"
}
```

To test your new plugins you can edit `~/.beerc` and set the plugins folder
to point to your local repository or to your user plugins:

```
#!/usr/bin/env bash
#BEE_PLUGINS="${BEE_HOME}/plugins"
BEE_PLUGINS="path/to/your/bee/plugins"
BEE_USER_PLUGINS="path/to/your/bee/plugins"
```

---

Thanks for your contribution and happy coding :)