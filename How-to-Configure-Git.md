This article explains the basic configuration details for Git. This will modify your global `~/.gitconfig` file.

Open `Terminal` on macOS or `Git Bash` on Windows. Enter each line below, one line at a time:

Required Settings
```
git config --global user.name "Your Name Here"
git config --global user.email "Your Email Here" # tip: use lowercase letters!
git config --global core.editor nano # or vi, vim, or emacs
git config --global http.sslVerify false
```

Recommended Settings
```
git config --global color.ui true
git config --global push.default simple
```

Verification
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

In `~/.bashrc`, `~/.bash_profile`, or `~/.zshrc`
Alias List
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