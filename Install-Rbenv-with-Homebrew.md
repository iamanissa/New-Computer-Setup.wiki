### Rbenv
The full instructions are at [https://github.com/rbenv/rbenv](https://github.com/rbenv/rbenv)
In short
1. Install rbenv
```
$ brew install rbenv
```
2. Run `rbenv init`
3. Close your terminal and reopen it so changes take effect.
4. Verify with rbenv-doctor script:
```
$ curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash
Checking for `rbenv' in PATH: /usr/local/bin/rbenv
Checking for rbenv shims in PATH: OK
Checking `rbenv install' support: /usr/local/bin/rbenv-install (ruby-build 20180424)
Counting installed Ruby versions: none
  There aren't any Ruby versions installed under `~/.rbenv/versions'.
  You can install Ruby versions like so: rbenv install 2.2.4
Checking RubyGems settings: OK
Auditing installed plugins: OK
```
5. Add this to the top of bashrc, bash_profile, or zshrc:
```
export PATH="$HOME/.rbenv/bin:$PATH"
eval "$(rbenv init -)"
```

#### To install a Ruby version
```
$ rbenv install 2.5.1
```

#### To set local ruby version
```
$ rbenv local 2.5.1
$ ruby --version 
> ruby 2.5.1
```


### RVM

To unintall do `rvm implode` 
