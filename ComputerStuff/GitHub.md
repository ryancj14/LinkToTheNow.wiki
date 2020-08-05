## How to submit a PR (Pull Request)

**1.** Go to the repository you would like to contibute to and click the Fork button in the top right corner.

![GitHub-1](https://github.com/ryancj14/LinkToTheNow/wiki/Images/GitHub-1.png)

**2.** Clone your forked repository and make a new branch. Checkout that branch and make the desired changes.

**3.** Whenever you commit, make sure to --signoff (or simply run `git cm` if your .gitconfig file includes the alias. See the end of this file for an example .gitconfig file). Also only add the necessary files to the commits. This way you are intentional and perfectly aware of what you will be contributing to the project.

**4.** Once you've committed the changes you would like to your repo (in GitHub), click on the compare changes button, and from there you will see the option to create a pull request. See the pictures below, but remember not to use your master branch like I did it. Better to make a branch with a specific name for your changes.

![GitHub-2](https://github.com/ryancj14/LinkToTheNow/wiki/Images/GitHub-2.png)

![GitHub-3](https://github.com/ryancj14/LinkToTheNow/wiki/Images/GitHub-3.png)

**5.** Finally, work with the repository members to clear up any issues and once the pull is accepted, it will be merged.
***

## Important Best Practices for Contributions
**_First_**, make sure you make each of your changes on different branches with names associated with the changes. Don't commit to your master branch. Keep the master branch of your fork open for updating to the most recent version of the main repository.

A few useful commands:
* `git branch -d [branch_name]`  (deletes the branch)
* `git branch -m \<old_name> \<new_name>`  (renames a branch)
* `git log --all --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit`  (from Prof. Nelson, good way to visualize all of your branches and commits, easily included in .gitconfig file under `lg` so that you can simply run `git lg`)
***

**_Second_**, you want to make sure your pull request is connected to the most recent version of the project. To do this, you can actually rebase your changes on top of the most recent master. This is something you will probably do after the changes are approved in Github.

Instructions for updating your forked repo branch with the most recent master from the main repository and rebasing branches, using symbiflow's fpga-tool-perf as an example:
1. `git remote add symbiflow https://github.com/SymbiFlow/fpga-tool-perf.git` (first time only)
2. `git fetch symbiflow`
3. `git checkout master`
4. `git pull symbiflow master`
5. `git push origin master` (this way your master is up to date with the upstream master)
6. `git checkout <branch>`
7. `git rebase master` (+ solve confilcts if there are some)
8. `git push --force origin <branch>`

Repeat steps 6-8 for each branch that needs to be updated. 

Repeat steps 2-5 every time your master needs to be updated.
***

**_Third_**, many projects have a coding standard. However, many symbiflow projects maintain their coding standard using yapf.

In the case of `fpga-tool-perf`, running `make format` standarizes the code. Look at the MakeFile of your project to see if one of your make commands will do this, like below:
```
format: ${PYTHON_SRCS}
	yapf -i $?
```
This goes through each python file and standardizes it. Thus, you will want to run this command as the last step for any pull request you make.
***

**_Fourth_**, you will want to condense all of your changes (commits) down to one commit summarizing the changes. This should also be done after changes are approved in Github.

Instructions for squashing commits:
1. `git checkout <branch>`
1. `git rebase -i <master-commit-hash>`
2. Change the type of change you want to do to `s` (short for squash) for all the commits but the first (keep the first as `pick`)
3. Update the commit message (to briefly summarize all changes)
4. `git push --force origin <branch>`
***

## .gitconfig
If you don't have the alias section in your .gitconfig file, add it. Running `git cm` for signed-off commits and `git lg` to keep track of branches has been especially useful for me.

```
# This is Git's per-user configuration file.
[user]
        name = Ryan Johnson
        email = ryancj14@gmail.com
[alias]
        co = checkout
        ci = commit
        cm = commit -s
        pl = pull -S
        br = branch
        st = status
        unstage = reset HEAD --\n
        last = log -1 HEAD
        lg = log --all --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
        fetch = +refs/pull/*/head:refs/remotes/origin/pr/*
```