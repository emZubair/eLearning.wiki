# Setting Up Multiple Git Accounts On Mac

The first step is to generate ssh keys for the profiles. For this go to `.ssh` folder
```terminal
cd ~/.ssh
```
Now let's create the ssh key for the first account
```terminal
ssh-keygen -t rsa -C example@account1.coum" -f "github-account-one"

```
The `-f` is used to specify the file name, after running it'll generate two files in the `.ssh` folder `github-account-one` & `github-account-one.pub`. Here the `.pub` file is the public key that can be added to the version control side.

Now let's create the ssh keys for the second account, run 
```terminal
ssh-keygen -t rsa -C example@account2.com" -f "github-account-two"
```

Now we need to add the ssh keys to ssh-agent on the macOS, run the following commands
```terminal
$ ssh-add --apple-use-keychain ~/.ssh/github-account-one
$ ssh-add --apple-use-keychain ~/.ssh/github-account-two
```

Create/Update Create Github Config 
Now we need to update the config file inside the .ssh folder, if doesn't exist, go ahead a create one. Type vi ~/.ssh/config and enter the following data
```terminal
#Account 1 for Github
Host github.com-account1
    HostName github.com
    User git
    IdentityFile ~/.ssh/github-account-one
#Account 2, Using Azure
Host ssh.dev.azure.com
    HostName ssh.dev.azure.com
    User git
    IdentityFile ~/.ssh/github-account-two
```
The above config file specifies that Account 1 will be using GitHub while Account 2 will be using Azure Repos. If both of your accounts use Github, then keep the HostName values the same for each profile, here we are pointing to the private SSH key file that each account should use.
You are now ready to use both accounts on your system. 

## Auto Switching Account 
Now ssh keys for both accounts are created, let's add a small script into the `.zshrc` file which will auto-switch the profile based on the current directory. 
Copy/paste the following script into your bash profile file
```terminal

function switch_git_profile() {
    if [[ "$PWD" == /Volumes/projects* ]]; then
        # Switch to the specific GitHub profile
        git config --global user.name "account1"
        git config --global user.email "example@account1.com"
    else
        # Switch to the default GitHub profile
        git config --global user.name "account2"
        git config --global user.email "example@account2.com"
    fi
}

# Call this function every time the prompt is displayed
precmd_functions+=(switch_git_profile)
```

The above script will set the `account1` profile whenever you navigate to any of the sub-directories under `/Volumes/project/` otherwise the second profile will be activated in all other directories. 

To test, type `cd /Volumes/projects/` once inside the directory type `git config user.name` it should display `account1`. 
Happy Coding