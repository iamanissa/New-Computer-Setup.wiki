## Instructions
This is from [https://brew.sh/](https://brew.sh/)

1. Open the Terminal and run:

    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
2. Turn off Homebrew analytics if you want to prevent sending info to Homebrew:
    1. Add `export HOMEBREW_NO_ANALYTICS=1` to your `~/.bashrc` or `~/.zshrc` file.
    1. Run `brew analytics off`.