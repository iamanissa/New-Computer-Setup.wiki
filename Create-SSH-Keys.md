### MacOS High Sierra (Sierra & El Capitan)
Directsions can also be found [here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

1. In Terminal
    ```
    $ mkdir -p ~/.ssh
    ```
    This creates a `.ssh` folder for you in your home directory or fails silently if the folder exists.
1. Run this command to generate the public/private key pair:
        ```
        $ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
        ```
        Replace email with your own email address and use **Lowercase** letters for email
1. You will be prompted 3 times:
    1. When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.
    ```
    Enter a file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
    ```
    1. The next two prompts are "Enter passphrase" and "Enter same passphrase". If you do not want to create a passphrase, just press `ENTER` twice. If you choose to create a passphrase the screen won't show any characters while you are typing (this is a security feature). 
    ```
    At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".
    Enter passphrase (empty for no passphrase): [Type a passphrase]
    Enter same passphrase again: [Type passphrase again]
    ```
1. Finish the instructions from [here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) for Adding your SSH key to the ssh-agent

1. Set the persmissions on the ssh files and folder. If you don't do this, you may get failure message about the `.ssh` folder being insecure when you clone your first repo.
```
chmod 700 ~/.ssh             # This corresponds to (drwx------)
chmod 644 ~/.ssh/id_rsa.pub  # This corresponds to (-rw-r--r--)
chmod 600 ~/.ssh/id_rsa      # This corresponds to (-rw-------)
```
When this is complete, you should have `id_rsa` and `id_rsa.pub` files inside your `~.ssh` folder.