This page contains some setup instructions.

## Installation

We need to install git locally. 

For Windows users, [git for Windows](https://gitforwindows.org/) is the recommended option. Alternatively, you can download it for your OS at [this link](https://git-scm.com/downloads).


## SSH keys

It is quite convenient to use an SSH authentication method to clone, pull, and push. 
To do this, simply follow the two steps below to generate an ssh key and add it to Github.

Some remarks:
- You should do this for each device on which you plan to use git.
- When you clone the repo, clone it using the "ssh" option to exploit the SSH key.

### 1. Generate an ssh key

You can follow any guide online, like this [one from GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). But basically, the steps are:

a. Open a terminal (if you are on Windows, you can use Git bash that you have installed in the previous step, otherwise you might need to install manually `open-ssh`)
b. Type `ssh-keygen -t ed25519 -C "your_email@example.com"`
c. When you're prompted to "Enter a file in which to save the key", you can press Enter to accept the default file location.
d. Then, you will be asked to type a passphrase. You can leave it empty, so you don't need to type it every time you use git!

### 2. Add it to git

That's easy! Just follow [this tutorial](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).