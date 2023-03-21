# GitHub
**1. Git Configuration:** Git config (configuration) is a function through which we can set multiple configurations of git. This configuration file is stored at three different place. Using these files GitHub recognize the user and other things. Git configuration are of three type they are:
*  Local
*  Global
*  System

Few configuration commands are:

     1. Git config --list

Using this command we can see all the git config (configuration) properties. These properties can be of any type global, local or system. For example

![image](https://user-images.githubusercontent.com/62072174/226263076-980bfb54-4924-472b-b1de-1a353e2c97c4.png)

In the above figure we can see that there are two **init.defaultbranch** this property is used for setting up the default branch at the time of initializing any empty git repository.

     2. git config --local property name property value
By using above command we can set any property value for local or current repository. If we will not use any option like (--local, --global, --system) then by default it will take local. For Using this local we need to be in an initialized repository folder or else it will throw an error like **fatal: not in a git directory.** All the property are set in the config file which is present inside **project-repository\.git\config**

     3. git config --global property name property value
By using the above command we can set the properties globally. Global level config is user specific. By using this option we can set properties for user. The config file is present inside C:\user\user_name\.gitconfig. 

     4. git config --system property name property value
By using the above command we can set the properties for complete system. System level config is system specific. By using this option we can set properties for system. The config file is present inside C:/Program Files/Git/etc/gitconfig.

     5. git config --list --show-origin
By Using this command we can see all configuration file destination.

     6. git config user.name
By using the above command we can set the user name. This user name will be displayed in the commit section. That which user has committed this particular code. This command can used as **git config --global user.name "vishal singh"**

**2. Repository:** Git repository can be considered as a directory which contains all the files. Repository is used to differentiate the different versions of a project. A VCS or the version control system is used to create these versions and store them in a specific place termed a repository. For example we have an up and running website, then we cannot make changes directly to that repository so, here we can differentiate the repository as production and development. 
Basic commands are:

     1. git init .
In the above command we are initializing the current directory as a empty git repository. Dot is used for current directory instead of dot we can also specify the path of any directory for initialization. 

     2. git clone https://github.com/vishalsingh456/training-assignment.git
By using above command we can clone any repository in our local workspace (local system). 

     3. git add
The git add command is used to add file contents to the Staging Area.


**3. commit:** git commit is used to record the changes in the repository. It is the next command after the git add. Every commit contains the index data and the commit message. Every commit forms a parent-child relationship. When we add a file in Git, it will take place in the staging area. A commit command is used to fetch updates from the staging area to the repository.

Basic commands are:

     1. git commit
Above command will commit the changes and generate a commit-id. The commit command without any argument will open the default text editor and ask for the commit message. We can specify our commit message in this text editor and save the file to commit the changes.

     2. git commit -a 
The commit command also provides -a option to specify some commits. It is used to commit the snapshots of all changes. This option only consider already added files in Git. It will not commit the newly created files.

     3. git commit -m "commit message"
The commit command with -m option provide us the advantage to write the commit message in command line (terminal) only. We can specify our message along with command in double inverted commas. 

     4. git commit -am "commit message"
We can also use the -am option for already staged files. This command will immediately make a commit for already staged files with a commit message.


**4. Stages of a file:**  In git we have basically four stages they are
* Untracked
* Tracked
* Staged
* Modified/Dirty

These stages are used to keep a track of file. If we have added any new file then it can be considered as **Untracked.** If we have commit a file but not added in the working directory then it is known as **Tracked.** In **stage** the file is ready to be committed and is placed in the staging area waiting for the next commit. At last if a file is changed but not yet staged then it is known as **Modified or Dirty**

![image](https://user-images.githubusercontent.com/62072174/226299939-90aa37c7-f356-4c04-a5cb-9f259a718ea8.png)

**5. gitignore:** It is file containing names of other files which can be ignored by git while pushing file to the repository or while adding file to the stage area. This is basically done because sometime we don't want to push some specific files in git. For example if we are working on react-js then we never track node module folder. Therefore it is added in gitignore file.

**6. Diffing:**  Diffing is a function that takes two input data sets and outputs the changes between them. git diff is a multi-use Git command that when executed runs a diff function on Git data sources. Basically it gives us the details of update in new file in compare with last staged file. git diff

**7. Branching:** A branch is a version of the repository that diverges from the main working project. It is a feature available in most modern version control systems. A Git project can have more than one branch.

![image](https://user-images.githubusercontent.com/62072174/226340044-4307054f-90d1-4a00-9f0e-0bd1f23633d4.png)

There are few basic commands for branching. 

     1. git branch
     2. git branch --list
Both command is used for to see all branches of that repository.

     3. git branch <branch name>
By using this command user can create a new branch in present repository.

     4. git branch -d <branch name>
This command will delete the branch having the name specified above.

     5. git branch -D <branch name>
This command will delete the branch forcefully irrespective of the staging area.

     6. git branch <old branch name> <new branch name>
This command will change the branch name. we have to provide old branch name followed by new branch name.

     7. git branch checkout <branch name>
This command will change the branch. For example if we want to change the current branch then we can use this command.

**8. Log command:** In git we can see all the commits using **`git log`** command. The output contains following part

* A commit hash
* Commit Author metadata
* Commit Date metadata
* Commit title/message

with this we can also use many options with `git log`, they are `git log --online`  `git log --start`  `git log --patch`  `git log --graph`


**9.  Checkout, Reset and Revert:**  Checkout is used for switching the branches in any  Resetting is a way to move the the current tip of a branch to a previous commit. Git reset is a simple way to undo changes that haven’t been shared with anyone else. This is because git reset changes the history of the repository and so should only be used when changes have not been made public, such as when pushed to a remote repository. Commands `git reset HEAD~1` `git reset -- hard HEAD~2` `git reset --soft HEAD~3`. At a surface level, git reset is similar in behavior to git checkout. Where git checkout solely operates on the HEAD ref pointer, git reset will move the HEAD ref pointer and the current branch ref pointer.


The git revert command can be considered an 'undo' type command, however, it is not a traditional undo operation. Instead of removing the commit from the project history, it figures out how to invert the changes introduced by the commit and appends a new commit with the resulting inverse content. 

* git revert is used to remove the commits from the remote repository. syntax: `git revert <commit id of the commit that needs to be removed>`


**10. Cherry Pick:** Cherry-picking in Git stands for applying some commit from one branch into another branch. In case you made a mistake and committed a change into the wrong branch, but do not want to merge the whole branch. You can revert the commit and apply it on another branch. Cherry-pick is a useful tool, but always it is not a good option. It can cause duplicate commits and some other scenarios where other merges are preferred instead of cherry-picking.
Basic commands:

     1. git cherry-pick <commit id>

**11. Merge Conflict:** When more then one developers work on same file and code and then push the code. At that time when they try to merge git raise an error know as merge conflict. It says that this file is this file is being edited by more then one person and git get confused that which part he need to keep. To solve this issue developers seat together and then solve the issue.

**12. Stashing:** Sometimes you want to switch the branches, but you are working on an incomplete part of your current project. You don't want to make a commit of half-done work. Git stashing allows you to do so. The git stash command enables you to switch branches without committing the current branch.

Basic commands:

     1. git stash
By using above command we can save the changes locally and then we can easily change the branch without any data loss.

     2. git stash <stashing Message>
We can also provide a message while stashing our changes using above command.

     3. git stash list
If we want to check the list of our all stash, then we can use above command.

     4. git stash apply
We can apply all the stashed changes by using above command. By doing this we can re-apply the changes that you just stashed by using the git stash command.

     5. git stash apply <stash id>
If we have more then one stash changes then we can use above command to re-store any particular stash. Id is the index of the stash.

     6. git stash show
The above command will show the file that is stashed and changes made on them.

**13. Remote:**  Remote repositories are versions of your project that are hosted on the Internet or network somewhere. You can have several of them, each of which generally is either read-only or read/write for you.

* This command authorizes you to create, view, and delete connections to other repositories present in the system.
* Some crucial commands are as follows: `git remote` `git remote -v` `git remote add <name_file> <url>` `git remote rename <old-name> <new-name>`


**14. Pull & Push:**  The git pull command is a combination of git fetch which fetches the recent commits in the local repository and git merge, which will merge the branch from a remote to a local branch also 'remote_name' is the repository name and 'branch_name' is the name of the specific branch.
* The git push command is used to transfer or push the commit, which is made on a local branch in your computer to a remote repository like GitHub.
* Crucial commands are as follows: `git push 'remote_name' 'branch_name'` `git pull 'remote_name' 'branch_name'`

**15. GitHub & GitLab:** GitLab : GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process. It provides a variety of management by which we can streamline our collaborative workflow for completing the software development lifecycle. It also allows us to import the repository from Google Code, Bitbucket, etc. 


Following are some features of GitLab: 

* Open-source community edition repository management platform.
* Easy Maintaining of a repository on a server.
* Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.
* More Spontaneous User interface and authentication features.
* User Permission and Branch protection are enhanced.


GitHub: GitHub is a repository hosting service tool that features collaboration and access control. It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository. 
Following are some features of GitHub: 


Specifies milestones and labels to the projects.
* Comparison view between branches is allowed.
* GitHub Pages allows us to publish and host websites within GitHub.
* Syntax highlight feature.
* It allows third-party API integrations for bug tracking and cloud hosting.


**16. Merge Request:**  A merge request is simply a request from a user to merge their code from one branch to another, typically to the master branch. Git merge requests (MR) are the foundation of the GitLab version control platform. They are called merge requests because their final action is merging the branch with the main feature branch.


**17. Pull Request:**  Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.


**18. Merge vs Pull**  Their difference lies in which site they are used; GitHub uses the Git pull request, and GitLab uses the Git merge request.

* Consider both of them the web-based version of saying to a project team, "Hey guys, I've been working on this cool thing, and I want to add it to our collective work. Is everyone cool with this? If not, can you suggest any edits or tweaks? Otherwise, I plan to add my work now."
* Remember that, in both cases, there’s a difference between the request and the command. For example, users initiate a pull request because they want to execute a Git pull command, and users submit a merge request when they want to run Git merge.

**19. Forking:** A fork is a rough copy of a repository. Forking a repository allows you to freely test and debug with changes without affecting the original project. One of the excessive use of forking is to propose changes for bug fixing. To resolve an issue for a bug that you found, you can:


* Fork the repository.
* Make the fix.
* Forward a pull request to the project owner.

The forking and branching are excellent ways to contribute to an open-source project. These two features of Git allows the enhanced collaboration on the projects. Forking is a safe way to contribute. It allows us to make a rough copy of the project. We can freely experiment on the project. After the final version of the project, we can create a pull request for merging. It is a straight-forward process.







     











