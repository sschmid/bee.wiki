# Setup

For some plugins to work, you need to create a file called `.beerc` in your project folder.
It's a like a configuration file that will contain all required variables and your custom code.
Navigate to your project and create a new `.beerc` file.

```
$ cd MyProject
$ bee new
```

Open `.beerc` in a text editor and specify the project name and plugins you'd like to use.

```
BEE_PROJECT="MyProject"
BEE_VERSION=0.39.0
PLUGINS=(git version)
```

For a complete list of all available plugins run:

```
$ bee pull
$ bee plugins -a
```

Some plugins require specific variables to be set in order to work properly.
Run the `new` command with a list of all desired plugins as arguments to print a sample code template for all required variables.

```
$ bee new git version
```

This will print the required code and copies it to the clipboard. Paste it into your `.beerc`
and modify the variables to fit your needs.

```
#!/usr/bin/env bash
BEE_PROJECT="MyProject"
BEE_VERSION=0.39.0
PLUGINS=(git version)

# version
VERSION_PATH=version.txt
```

Plugins extend bee and provide additional commands. To see the full list of available commands run:

```
$ bee commands
```

Some plugins require additional resources. Run the `res` command to copy resource files to `BEE_RESOURCES`.

```
$ bee res git version
```

See the `BEE_RESOURCES` folder and make changes to the files if needed.

You're now set up and you can start running commands!

```
$ bee version::write 0.1.0
```

# Add custom commands

`.beerc` is not only a configuration file but also a plain old bash script file. You can add any custom code you like.
Add your first custom command like this:

```
myproject::my_command() {
  log_func
  log_info "My first command!"

  # run any of the available commands
  log "Writing version..."
  version::write 0.1.0
  echo "The version is: $(version::read)"
}
```

Run `bee commands` and you will see that `myproject::my_command` is now available, too.

```
$ bee myproject::my_command
```

Running `bee myproject::my_command` results in this:

```
################################################################################
# 🐝 myproject::my_command
################################################################################

################################################################################
# 🐝 My first command!
################################################################################
🐝 Writing version...
0.1.0
The version is: 0.1.0
🐝 bzzzz (0 seconds)
```

# Add your own plugins

To add your own plugins you can edit your project `.beerc` or your global system `~/.beerc` and add a plugin registers:

```
#!/usr/bin/env bash
BEE_PLUGIN_REGISTRIES=(
  git@github.com:sschmid/beehub.git
  # add your plugin registers
  git@github.com:<username>/beehub.git
)
```

[**Explore plugins**](https://github.com/sschmid/bee/tree/master/plugins) to get inspired!
