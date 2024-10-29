This page is intended as a very basic guide to get a project cloned and start editing it.

For more info on git commands, check out this awesome cheat sheet: 
https://education.github.com/git-cheat-sheet-education.pdf

# Installing git
Download for your OS from
https://git-scm.com/
and follow the installation instructions. The default settings are mostly okay, although you may want to choose a different editor than Vim if you've never used vim before. 

(If you're using Linux you probably already know what to do)

The first time you set up git on a computer you'll also have to set up SSH keys for your computer. You can follow this guide to do that: 
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=windows
# Downloading (Cloning) A Project
Go to the GitHub page for the project and copy the SSH address to clone the project
![image](https://github.com/user-attachments/assets/ce8404e6-3d88-4448-b1f1-7776be231ea9)

Open git bash in a folder where you want the project folder to be created and run `git clone git@github.com:broncoracing/xxxxxxx.git` (Replace with the address copied in the previous step).
You can also do this with a git GUI tool of your choice if you prefer.

Use the `cd` command to open the new folder that was created (Ex: `cd bspd/`)

Next, run `git submodule update --init --recursive`. This command checks for any git repos included as part of the original repo you cloned and clones them as well.

![image](https://github.com/user-attachments/assets/d979aa16-32c1-4f57-9742-84140b03ea84)

Now you're all set to view/edit/compile the project files on your computer.

# Pushing changes to a project
Git tracks changes you make by first "staging" them (`git add`), then "committing" (`git commit`) which bundles the changes into a "commit" and saves them locally on your computer, and finally "pushing" them (`git push`) to the remote git repository (In our case, the one hosted by Github).

Once you've made changes to the repository you want to save/push, run the following commands:

`git add .` Stages all changed files so they will be part of the next commit

`git add someFolder/filename` Stage a specific file



`git commit -m "Message describing what changes you made"` Create a commit with all of the staged changes. You can include a commit message in the command like this, or just run `git commit` and Git will open a text editor to write a commit message.

`git push` Push changes to upstream git repo (In this case, push changes to GitHub).