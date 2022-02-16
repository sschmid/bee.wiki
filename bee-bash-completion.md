# bee bash completion

Add this to your `~/.bashrc` file to enable bee auto-completion:

```
complete -C bee bee
```

If you're using [zsh](https://ohmyz.sh), please add those lines to your `~/.zshrc`

```
autoload bashcompinit
bashcompinit
complete -C bee bee
```
