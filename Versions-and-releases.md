# Version and release policy

## Semantic Versioning

Version strings are Major.Minor.Patch (M.N.P) according to [Semantic Versioning 2.0.0](https://semver.org/), in particular,

  **Major version zero (0.y.z) is for initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable.**

## Stable M.N.P releases (rare)

Github manual releases tagged vM.N.P on master branch are stable releases and auto-deploy to Anaconda Cloud `kutaslab/label/main` and PyPI as version M.N.P as stable release M.N.P, a snapshot, not subject to change.

## Development M.N.P.devX pre-releases (common).

Commits to dev branch tagged M.N.P.devX are auto-deployed to Anaconda Cloud `kutaslab/label/pre-release`. These .devX releases are work in progress, available for testing and general use but subject to (breaking) changes in subsequent .devX releases.

## Development and release cycle.

The cycle begins with all repo M.N.P versions synced: github branch master == branch dev == gh-pages == conda label/main == conda label/pre-release == PyPI == version M.N.P.

After a stable M.N.P release the development version on the **dev** branch (immediately) increments the patch P and resets the .devX extension to M.N.P+1.dev0. 

Subsequent commits to dev increment the .devX extension which TravisCI deploys to conda label/pre-release.

When development cycle ends, the .devX extension is dropped for the final development commit on dev branch which auto-deploys M.N.P to conda label/pre-release.

The dev branch with M.N.P. is pulled to master and (immediately) followed by a github manual release tagged vM.N.P which auto-deploys docs to gh-pages, conda label/main and PyPI.

At this point all the repos are synced: github branch master == branch dev == gh-pages == conda label/main == conda label/pre-release == PyPI == stable release M.N.P.

Example version sequence (chronological order, note Anaconda Cloud Files are sorted in reverse chronological order, newest first)

| version | branch master | branch dev | conda label main | conda label pre-release | PyPI | gh-pages |
| ------- |--- | --- | --- | --- | --- | --- |
| 0.0.9 | x | x | x | x | x | x |
| 0.0.10.dev0 |  | x |  | x |  | |
| 0.0.10.dev1 |   | x |  | x |  | |
| 0.0.10 | x | x | x | x | x | x |
| 0.0.11.dev0 |   | x |  | x |  | |

# Best practices

* Never work directly on the master branch in either local or github repos.
* Never `git rebase` any branch that lives on github, master or otherwise.
* If you `git rebase --interactive` on a local branch **only** modify commits that have not yet been pushed to github. 
* Never use git tags beginning with the letter `v` unless releasing a stable version.

* Always work on local branches and `git push origin` the changes to github.
* Always do your main debugging and testing on working branches. Once a pull request is started, changes should only be to fix issues with TravisCI, conda build, packaging, and deployment issues on TravisCI and Anaconda Cloud.


# Development Phase

## On the local computer and git repo

* Start a new working branch from the current master branch. It is usually a good idea to first sync the local repo with github master branch (with local changes added on through `--rebase`) like so:

   ```
   git checkout master
   git pull origin master --rebase
   ```
   Then create and checkout the new working branch from the updated local master

   ```  
   git checkout -b new_working_branch
   ```

* Make and test the revisions ... code, pytest.
* When tests pass, git commit the local working branch and push to github.
  * The first time you push, set the tracking branch like so:

    ```git push --set-upstream origin new_working_branch```

  * After that, you can push the current local branch with the short form:
 
    ```git push origin```


## Verify the push and CI

* Go to the repo on github.com and confirm the working branch is updated as expected.
* Go to travis-ci.com and confirm the latest commit passes the TravisCI build.

When the development is done on the working branch and TravisCI is passing, make a pull request (PR) to the **dev** branch on github, see next.

# Pull request (PR) to dev on github

This step refreshes the dev with reasonably solid changes and bug fixes between stable releases.

* First, confirm the version string in __init__.py increments is strictly M.N.P+1.devX where P+1 increments the patch version P of the previous stable release vM.N.P

* Make the pull request.

* When TravisCI passes, merge the pull request, which triggers a TravisCI build.

* After CI build confirm the merge deployed on Anaconda Cloud on label/pre-release.


# Stable release

Stable releases burn version numbers on PyPI so do all testing on dev branch and only do a stable release on master when everything is truly ready.

In quick succession:

* Double check the M.N.P version string on master in __init__.py increments the previous version string.

* On dev branch drop the .devX extension from the M.N.P.devX version string and commit.

* Make a pull request to master, tests pass and merge the PR.

* Check the version string on master __init__.py is M.N.P one last time.

* Do a manual github release tagged (exactly) vM.N.P with title M.N.P

* Verify the M.N.P version is uploaded on conda main and PyPI and the gh-pages docs refreshed.


# Semantic versioning summary: [](https://semver.org/)

  Package versions must have version strings `Major.Minor.Patch` that conform to Python PEP 440 semantic versioning guidelines, where `Major`, `Minor`, 
  and `Patch` are each a sequence of digits without leading 0's.

  Given a version number MAJOR.MINOR.PATCH, increment the:

  MAJOR version when you make incompatible API changes  
  MINOR version when you add functionality in a backwards compatible manner  
  PATCH version when you make backwards compatible bug fixes  

  Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

  Major version zero (0.y.z) is for initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable.