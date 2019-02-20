These dotfiles were created using the method described at https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/

```
git init --bare $HOME/.dotfiles
alias config='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
config config status.showUntrackedFiles no
```

To install on a new machine

```
git clone --bare git@github.com:imothee/dotfiles.git $HOME/.dotfiles
alias config='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
config config status.showUntrackedFiles no
config submodule update --recursive --init
```

Fix the copy paste issues
```
brew install tmux zsh reattach-to-user-namespace
```