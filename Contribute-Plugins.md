# Contribute Plugins

You can read general information about contributing to bee in [CONTRIBUTING.md](https://github.com/sschmid/bee/blob/master/CONTRIBUTING.md)

The best way to get started is to clone the bee sample plugin: https://github.com/sschmid/bee-sample

# Conventions

Name your plugin something simple, e.g. `sample`.

1. Create a new folder with your plugin name within the plugins folder.
2. Start every plugin with `#!/usr/bin/env bash`
3. Implement the `_new` function by prepending your plugin name, e.g. `sample::_new`.
This function must echo the plugin name followed by all its dependencies and all required variables with
reasonable default values. Variables should be all uppercase and start with the plugin name, e.g. `SAMPLE_MESSAGE `
4. If your plugin has any dependencies to other plugins you have to implement the `_deps` function by prepending your plugin name, e.g. `sample::_deps`. This function must echo all dependencies.
5. Add commands. Commands are functions that start with the plugin name, e.g. `sample::doSth`.
Functions that don't start with the plugin prefix will not be listed when running `bee commands` but can be used as helper functions.
6. If your plugin requires additional files, please create a `resources` folder and provide sample files
7. Add a README.md with these sections:
    - List of commands with explanations and examples
    - List of bee dependencies and 3rd party dependencies

See existing readme for reference:
- https://github.com/sschmid/bee-changelog
- https://github.com/sschmid/bee-ios
- https://github.com/sschmid/bee-android

To test your new plugins you can edit `beerc` and source the plugins.

---

Thanks for your contribution and happy coding :)