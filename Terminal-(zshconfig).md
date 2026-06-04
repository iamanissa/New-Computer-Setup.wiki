```
#####################
#  Bash Completion  #
#####################
if [ -f /opt/local/etc/profile.d/bash_completion.sh ]; then
  . /opt/local/etc/profile.d/bash_completion.sh
fi

#########################
#  Refresh Environment  #
#########################

alias refresh-environment="
echo 'Resetting Development Environment...' &&
echo '' &&
echo 'Bundling and Yarning...' &&
echo '' &&
bundle && yarn && sleep 15 &&
# bundle && yarn && make docker-down && make docker-up && sleep 15 &&
echo 'Running migrations...' &&
rake db:migrate && git checkout db &&
echo '' && echo 'Environment has been successfully reset!!! Happy Hacking!!!'
"

###############
#  OH-My-ZSH  #
###############
...
ZSH_THEME="awesomepanda"

ZSH_DISABLE_COMPFIX=true

# New line before prompt
precmd() { print "" }

...


# Which plugins would you like to load?
...
plugins=(git)

source $ZSH/oh-my-zsh.sh

...
# Example aliases
alias zshconfig="code ~/.zshrc"
# alias ohmyzsh="code ~/.oh-my-zsh"

# Terminal
alias latr="ls -latr"

# Rails
alias rs3="rails s -p 3333 -b 0.0.0.0"
alias anyfile="cd ~/workspace/anyfile"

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

alias gwip='git add -A; git rm $(git ls-files --deleted) 2> /dev/null; git commit --no-verify --no-gpg-sign -m "WIP"'
alias gunwip="git log -1 --pretty=%B | grep -q 'WIP' && git reset --soft HEAD~1 && echo 'Reset successful: Last commit was a WIP.' || echo 'No action: Last commit does not contain WIP.'"

alias po="echo 'Ah push it' && git push origin && echo 'PUSH IT REAL GOOD'"
alias mig='bundle exec rake db:{migrate,test:prepare} && git checkout db/structure.sql'
function nuke {
  git branch -D $1
  git push origin :$1
}

...

```