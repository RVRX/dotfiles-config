# git

Requires delta: https://dandavison.github.io/delta/installation.html

```sh
brew install git-delta
```

`delta.gitconfig` holds only portable settings (pager, diff filter, conflict style).
It is **included** from `~/.gitconfig` rather than copied, so identity and other
machine-specific settings stay in the live file and out of this repo:

```sh
git config --global include.path '~/dotfiles-config/git/delta.gitconfig'
```

which adds to `~/.gitconfig`:

```ini
[include]
	path = ~/dotfiles-config/git/delta.gitconfig
```
