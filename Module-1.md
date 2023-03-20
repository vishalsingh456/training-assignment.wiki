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

**2. Repository: ** 













