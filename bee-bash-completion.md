# bee bash completion

bee comes with [bee-completion.bash](https://github.com/sschmid/bee/blob/master/bee-completion.bash) which will add auto-completion support for bee.

[Figure out the appropriate file](https://hackernoon.com/bash-profile-vs-bashrc-vs-bin-bash-vs-etc-bash-tutorial-help-example-not-found-command-linux-mac-1c7f98c11186) for your system setup and source `bee-completion.bash`

```
source /usr/local/opt/bee/bee-completion.bash
```

Alternatively, there's also a default folder for bash completion files. This folder may vary depending on your system setup. I suggest to google the appropriate location for your setup.

If you use [zsh](https://ohmyz.sh) add those lines to your `.zshrc`

```
autoload bashcompinit
bashcompinit
source /usr/local/opt/bee/bee-completion.bash
```