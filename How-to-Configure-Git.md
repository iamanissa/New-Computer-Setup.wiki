This article explains the basic configuration details for Git. This will modify your global `~/.gitconfig` file.

### Instructions

Open `Terminal` on macOS or `Git Bash` on Windows. Enter each line below, one line at a time:

#### Settings List
```
git config --list # See list of setting
git config --list --show-origin # See where that setting is defined (global, user, repo, etc...)
```


#### Required Settings
```
git config --global user.name "Your Name Here"
git config --global user.email "Your Email Here" # tip: use lowercase letters!
git config --global core.editor vim # or vi, nano, or emacs
git config --global http.sslVerify false
```

#### Recommended Settings
```
git config --global color.ui true
git config --global push.default simple
git config --global pager.branch false  # When running git branch, branches appear in same window
```
#### Recommended Aliases
```
git config --global alias.logg 'log --oneline --graph --decorate'
git config --global alias.sync '!git fetch origin && git remote prune origin && :'
git config --global alias.reebase-master '!git fetch origin master:master && git rebase master'
git config --global alias.co checkout  # alias allows you to do `git co` instead of `git checkout`
git config --global alias.b branch
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"
git config --global alias.tree "ls-tree --full-tree -r HEAD"
git config --global alias.ls "ls-files"
```

#### Verification
Open the `~/.gitconfig` file by typing `$ vim ~/.gitconfig`. At a minimum, it should have:
```
[user]
  name = Your Name Here
  email = Your Email Here
[http]
  sslVerify = false
[core]
  editor = nano
```

#### Alias List
Enter this in `~/.bashrc`, `~/.bash_profile`, or `~/.zshrc`

```
# Config aliases
alias zshconfig="vim ~/.zshrc"
alias ohmyzsh="vim ~/.oh-my-zsh"

# Terminal
alias latr="ls -latr"

# Rails
alias rs3="rails s -p 3333 -b 0.0.0.0"

# Bundler
alias ber="bundle exec rspec"
alias bi="bundle install"
alias b="bundle"
alias be="bundle exec"
alias gmi="gem install"

# Rake
alias rc="rails console"
alias rg="rails generate"
alias rdp="rake db:drop"
alias rdm="rake db:migrate"
alias rdc="rake db:create"
alias rdtp="rake db:test:prepare"

# Git
alias gs='git status '
alias ga='git add '
alias gb='git branch '
alias gi='git commit'
alias gim='git commit -m '
alias gd='git diff'
alias go='git checkout '
alias gk='gitk --all&'
alias gx='gitx --all'
alias st='git stash save'
alias stl='git stash list'
alias pop='git stash pop'
alias got='git '
alias get='git '
alias po="echo 'Ah push it' && git push origin && echo 'PUSH IT REAL GOOD'"
```
After entering aliases don't forget to `source ~/.zshrc` or source which ever file OR restart terminal so the aliases will be set.