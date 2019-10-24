# Adding a feature

## Best practices

> * Never work directly on the master branch in either local or github repos.
> * Never `git rebase` any branch that lives on github, master or otherwise.
> * Never use git tags beginning with the letter `v`.

> * Always work on local branches and `git push origin` the changes to github.
> * Always do your main debugging and testing on working branches. Once a pull request is started, changes should only be to fix issues with TravisCI, conda build, packaging, and deployment issues on TravisCI and Anaconda Cloud.

## General develop-and-release cycle

### I. Develop

* start a new working branch from the current master branch
* increment and commit the `.dev` version number in __init__.py and conda/meta.yaml according to semantic versioning and PEP guidelines (see below).
* do your revisions ... new code, new pytests, incremented version number ... on the working branch
* push the working branch to github which triggers TravisCI tests on the working branch
* when all the TravisCI passes, make a pull request for the working branch onto master

### II. Release on github and Anaconda Cloud

* Confirm in the source that the package __init__.py and conda meta.yaml {% version = Major.Minor.Patch %} versions are identical, strictly numeric Major.Minor.Patch and incremented appropriately relative to the latest release. See below for the version scheme.

* Confirm that there is no version of the package in the kutaslab channel on Anaconda Cloud with the same Major.Minor.Patch.

* On github, go to Releases, make a new release and use (exactly) the tag vMajor.Minor.Patch i.e., the package version preceded by a single lowercase letter v

## Local Workflow

> This assumes all your work in the repo has already been committed to working branches.

# Useful git commands

```
git checkout master
git pull origin master --rebase   # update your local master version N.N.N with the latest from github
git branch working_branch
git checkout working_branch  # now your working branch should be mergeable with master N.N.N
```

## Local-to-github interaction

1. When the local working branch is ready to for github, push it from local to the github repo like so: 

    `git push -u origin <branch_name>` the first time
    `git push origin` after that

* Monitor the TravisCI builds.

* Revise the local branch, commit, and push again as needed to fix the errors. Anything you can do to test locally, do locally.

2. When the working branch passes TravisCI, make a pull request (PR) onto the master branch.

* Monitor the TravisCI builds.
* Revise the local branch, commit, and push again as needed to fix the errors. Anything you can do to test locally, do locally.




# Version Scheme

Package versions must have version strings Major.Minor.PatchSegment that conform to Python PEP 440 semantic versioning guidlines, where `Major`, `Minor`, and `Patch` are each a sequence of digits without leading 0's and the Segment is (strictly ordered) `.devN`, `aN`, `bN`, `rcN`, for development, alpha, beta, and release candidate versions respectively.

A version sequence might go like so
Current release: 0.3

Example
Bugfix
0.3.1.dev0  development in progress
0.3.1.dev1  development done, ready to install
0.3.1

New feature and/or usage
0.4.dev0  development in progress
0.4.dev1  development done, ready to install
0.4a0   pre-release alpha ... still whittling
0.4b0   pre-release beta, wider use
0.4rc0  we think it is ready to roll out but have been wrong before
0.4   stable release

 