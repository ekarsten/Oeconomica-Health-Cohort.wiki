# Git

Git is a software system for backing up files and doing version control. Using git, you can always go back to a point when your code was working if you mess it up at a later save point.

# GitHub

GitHub is the website you are on right now. It is an online repository for storing code using the git system, but it takes it to a whole new level when it comes to collaboration on coding projects.

# Navigating Github

There are only a few parts of GitHub that you really are going to need to use.
* The tab you are currently in is the **Wiki tab** where I have made a little encyclopedia of information that is useful to our project.
* The **Issues tab** is a place where we create tasks called "issues" that we want to complete. For example, an issue might be called "write code to clean data" and then below the issue would be a conversation between project collaborators about how they are addressing that issue.
* The **code tab** is where all the files we upload to GitHub live and can be viewed
   - A branch is a version of the code. The idea between branches is that different people working on the same code can each have their own branch that they work on simultaneously. There is then a way to later on merge the changes from branches together by creating something called a pull request in the pull requests tab. Generally, you will work on your code in a branch titled "your_name" and then create a request to merge into the "master" branch when you have great code that works and should be slotted into the project. In the upper left corner of the code tab, there is a drop-down menu that says "branch: master." This is how you change what branch you are in.
* The **pull requests tab** is where requests to merge branches of code go.

# What is a commit?

A commit is a way of saving the progress you have made on a piece of code so that you can in the future refer back to that save checkpoint.

# To do: install git and get setup on GitHub

1. The first thing you are going to want to do is [click this link](https://github.com/join) and follow the simple instructions to create a GitHub account.
   * Log in to your email account and confirm your email address.
2. Next you will need to install git on your computer follow [this link](https://git-scm.com/downloads) and click on the Git install that is appropriate for your computer.
3. Open the file that it downloads and click next until you reach the "adjusting your PATH environnment."
   * Select "Use Git from GitBash" as your text editor and click next
4. Continue clicking next to the default options and then click install.
5. Open RStudio
6. From the "tools" drop-down menu at the top of RStudio select "shell"
7. Type the following commands into the shell window that opens:

``git config --global user.name "Your GitHub Username" 
git config --global user.email username@mit.edu``
 

[Useful guide to commands in Git](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)