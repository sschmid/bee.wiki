# Setup

For some plugins to work, you need to create a file called `bee.sh`.
It's a like a configuration file that will contain all required variables and your custom code.
Navigate to your project and create a new `bee.sh` file.

```
$ cd MyProject
$ bee new
```

Open `bee.sh` in a text editor and specify the project name and plugins you'd like to use.

```
PROJECT="MyProject"
PLUGINS=(git utils version)
```

For a complete list of all available plugins run:

```
$ bee plugins
```

Some plugins require specific variables to be set in order to work properly.
Run the `new` command with a list of all desired plugins as arguments to print a sample code template for all required variables.

```
$ bee new git utils version
```

This will print the required code and copies it to the clipboard. Paste it into your `bee.sh`
and modify the variables to fit your needs.

```
#!/usr/bin/env bash
PROJECT="MyProject"
PLUGINS=(git utils version)

# git

# utils
UTILS_RSYNC_INCLUDE=bee/utils/rsync_include.txt
UTILS_RSYNC_EXCLUDE=bee/utils/rsync_exclude.txt

# version
VERSION_PATH=version.txt
```

Plugins extend bee and provide additional commands. To see the full list of available commands run:

```
$ bee commands
```

You're now set up and you can start running commands!

```
$ bee version::write 0.1.0
```