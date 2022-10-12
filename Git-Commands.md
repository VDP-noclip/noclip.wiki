# Git Commands

It is useful to know the git commands from the terminal. Sometimes it is faster to work with a terminal, and sometimes the terminal is the only solution!

However, one can rely one more user friendly tools (like the ones listed at the bottom of the page) or directly on Rider, which offers a very intuitive and complete interface to git.

## Basic Git commands

- **git clone** is used to copy a repository.\
``git clone username@host:/path/to/repository``


- **git add** is used to add files to the staging area.\
``git add filename``

- **git add --all** allows to add all the file that you had changed.\
``git add --all``

- **git commit** will create a snapshot of the changes and save it to the git directory.\
``git commit –m “Message to go with the commit here”``

- **git push** is used to send local commits to the master branch of the remote repository.\
``git push origin <branch-name>``

- **git checkout**  helps you to navigate between them.\
``git checkout <branch-name>``

- **git checkout -b** creates a new branch.\
``git checkout -b <branch-name>``

- **git branch** allows to show all the braches present in the repository.\
``git branch``

- **git pull** merges all the changes present in the remote repository to the local working directory.\
``git pull``

- **git merge** is used to merge a branch into the active one.\
``git merge <branch-name>``

## Useful tools for beginners (but not only!)

1. [VSCode](https://code.visualstudio.com/). A generic IDE. If you add the following extensions it becomes useful also to manage git:

    a. [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) extension

    b. [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)

2. [SourceTree](https://www.sourcetreeapp.com/). It allows you to inspect the history, manage branches, pull, push, amend commits, etc...

