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


**9.  Checkout, Reset and Revert:** 





     











