# bee bash completion

bee comes with [bee-completion.bash](https://github.com/sschmid/bee/blob/master/etc/bash_completion.d/bee-completion.bash) which will add auto-completion support for bee.
bee-completion will be installed in `/usr/local/etc/bash_completion.d`. If your shell doesn't pick up bee-completion automatically you may need to manually source it.

[Figure out the appropriate file](https://hackernoon.com/bash-profile-vs-bashrc-vs-bin-bash-vs-etc-bash-tutorial-help-example-not-found-command-linux-mac-1c7f98c11186) for your system setup and source `bee-completion.bash`

```
source /usr/local/etc/bash_completion.d/bee-completion.bash
```

If you use [zsh](https://ohmyz.sh) add those lines to your `.zshrc`

```
autoload bashcompinit
bashcompinit
source /usr/local/etc/bash_completion.d/bee-completion.bash
```