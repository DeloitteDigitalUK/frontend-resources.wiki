# Git basics

## History - why, when, who?

* Linux kernel is a massive open source project.
* In the 90s changes to software was managed by passing round files and patches.
* Early 00s used a revision control system called BitKeeper.
* New system? What does it need?
* Speed, simple, light weight branching model, distributed, able to handle large projects.
* Linus Torvalds
  * Created Git in 2005
  * Wrote Git in 2 weeks

## Git Basics

https://git-scm.com/book/en/v2/Getting-Started-Git-Basics#Snapshots,-Not- Differences

### How git stores files - snap shots not differences

![](https://git-scm.com/figures/18333fig0104-tn.png)

* Major difference between Git and any other VCS is the way Git thinks about its data 
* List of file-based changes. These systems (CVS, Subversion, Perforce, Bazaar, and so on) think of the information they keep as a set of files and the changes made to each file over time.

![](https://git-scm.com/figures/18333fig0105-tn.png)

* Git thinks of its data more like a set of snapshots of a miniature filesystem.
* Every time you commit, or save the state of your project in Git, it basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot.
* To be efficient, if files have not changed, Git doesn’t store the file again, just a link to the previous identical file it has already stored.
* Git thinks about its data more like a stream of snapshots.

### Three Stages

![](https://git-scm.com/figures/18333fig0106-tn.png)

* You modify files in your working directory.
* You stage the files, adding snapshots of them to your staging area.
* You do a commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.
* All locally

### What is a commit?

![](https://git-scm.com/figures/18333fig0301-tn.png)

* Everything in Git is check-summed
* This means it’s impossible to change the contents of any file or directory without Git knowing about
* The mechanism that Git uses for this checksumming is called a SHA-1 hash. This is a 40-character - 24b9da6552252987aa493b52f8696cd6d3b00373
* Git stores a commit object that contains a pointer to the snapshot of the content you staged.
* Author’s name and email, the message that you typed, and pointers to the commit or commits that directly came before this commit
* Its parent or parents: zero parents for the initial commit, one parent for a normal commit, and multiple parents for a commit that results from a merge of two or more branches.

### What is a branch?

![](https://git-scm.com/figures/18333fig0302-tn.png)

* A branch in Git is simply a lightweight movable pointer to one of these commits (source: https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

### What makes a commit message?

* Prepend all subject with ticket number
* Separate subject from body with a blank line
* Limit the subject line to 50 characters
* Capitalize the subject line
* Do not end the subject line with a period
* Use the imperative mood in the subject line
* Wrap the body at 72 characters
* Use the body to explain what and why vs. how

**Example:**

Current ticket number is DSC-54, current commit updates how we access database

**Message:**

```
DSC-49 Update database access
We were accessing data 
```

(source: https://chris.beams.io/posts/git-commit/)

### The Git folder

All the data that git needs for a project is in a (usually hidden) folder called .git
In here is all the data that git needs to track changes, but also in order to know who (you) makes the changes, and what remotes there are, their urls etc.
This is held in the git config, and can be set and viewed using the git config command
git config -l will list all the config, or you can edit the 'config' file under .git/

### Git remotes

You can have as many remotes as you like with git - it's all decentralised!
We typically have one remote - "origin" which acts as the shared source of truth that we do CI builds from, but essentially, it's just another git repo.
On more complex ways of working, we can fork repos and therefore have a fork remote and the 'origin' remote.
You can have a fellow colleagues git repo as a remote if you are pair programming remotely, or have a dumb git repo on a server somewhere (called a bare repo) which you can git push to, in order to deploy code.
https://www.digitalocean.com/community/tutorials/how-to-set-up-automatic-deployment-with-git-with-a-vps
git remote -v will display them on the command line.

### Git Hooks

Since git is performing a number of operations (commit, stage, pushing to remotes etc), you can actually do other things just as git is about to, or after these operations - these are called git hooks.
You can actually run scripts, do some sense checking, etc, etc at any of these stages by manipulating these hooks, under the 'hooks' script files in the .git folder.

http://githooks.com/

e.g. CI can run lint checks, or we can do linting, run unit tests before a commit locally.

https://github.com/typicode/husky/blob/dev/docs.md

### Branching strategy

Generally...

* Don't have long-lived branches!
* Developers make a feature branch for each ticket they work on - tickets types can be User Stories or Tasks
* When working on a Sub-task reference the main ticket (e.g. DSC-79-124)
* Feature branches follow the naming convention feature/ticket-number-short-description
* Keep up to date by merging or rebasing with master whenever updates are available 

**Example:**

Current ticket number is ST-50, current feature implements login 

**Branch Name:**

`feature/ST-50-login`

### Rebase vs Merge

As you need to keep your feature branches up to date with the ever-moving develop branch, and keep your branches fresh, you will need to do one of two things:

* Merge develop into your feature branch
* Rebase your branch (on top of develop)

#### Merging Develop into your feature branch

This is the simpler approach, and results in a single merge-commit of the updates from develop, and can be easily done via command line or GUI.
Obviously if you have been working on the same files that have changed, there will be git conflict that have to be resolved.
This approach does work well with beginners of git, but has the disadvantage of 'crowding' the git history with merge commits, but that generally isn't a real issue.

#### Rebasing your branch on develop

This approach makes for a cleaner git history, but is a more advanced approach. Reason? Because we are changing git history, and if you aren't careful, you can lose your work!
A rebase simply means that git will replay your commits on top of a chosen branch (usually master or develop on various projects).
So for every commit you've made in your branch, it will replay them (in your commit) order. If there are conflicts, you'll have to resolve them there and then.
If you've done lots of commits and changed lots of files, you'll have to resolve the conflicts on each replay, for every conflicted file = lots of work. Hence the reason for squashing commits first (see below).
git rebase develop
is the command to start a rebase.
git rebase --abort 
is the safety mechasism to get out!
git rebase --continue is to carry on the rebase after resolving each set of conflicts.
Word of warning: Only do a rebase when you know what you are doing.
Since you've rewritten git history, if you've already pushed to your origin branch, you need to do a forced git push. Bear this in mind if someone else is sharing your branch!

Also read this: https://www.atlassian.com/git/tutorials/merging-vs-rebasing

Local cleanup workflow is preferred to keep commit history clean

### Squashing commits

If you are finding you are making lots & lots of commits, you can squash those commits down to 1 by doing an interactive rebase
git rebase -i HEAD~3
will start to squash the last 3 commits into one.
During this operation you have a chance to rename the commit messsages accordingly.
This is an advanced operation and only do it if you know what you are doing - as you are rewriting git history! Again, you will need to do a force push if you have already pushed code.

https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history

https://nathanleclaire.com/blog/2014/09/14/dont-be-scared-of-git-rebase/

### Pull Requests

* Once a user story / sub-task / task is completed ensure you have done the following
    * Is the code well-tested*
    * Ran tests locally
    * Creative review
    * Functional review
    * Does it meet non-functional requirements (perofrmace, accessibility, security etc.)

* What constitutes well-tested code?
Some projects may require an arbitrary coverage percentage but this isn't a good metric for a number of reasons. We should still strive for high test coverage, 75% is a good baseline.
Please see https://martinfowler.com/bliki/TestCoverage.html

#### Pull Request Template 

The following template could be used to raise a PR.
 
```
#### What does this PR do?
 #### What are the relevant tickets? 
#### Where should the reviewer start? 
#### How should this be manually tested?
 #### Any background context you want to provide? 
#### Screenshots (if appropriate)
```