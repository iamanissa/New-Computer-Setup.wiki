### Mac
1. Create Github account if you don't already have one.
1. In the Terminal execute:
    ```
    pbcopy < ~/.ssh/id_rsa.pub
    ```
    This will copy your ssh key to your clipboard
1. Finish following instructions from here [Github docs](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

### Windows

To copy to clipboard do
    ```
    cat ~/.ssh/id_rsa.pub | clip
    ```