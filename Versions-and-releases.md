# Version and release policy

* Version strings are Major.Minor.Patch (M.N.P) according to [Semantic Versioning 2.0.0](https://semver.org/), in particular,

  **Major version zero (0.y.z) is for initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable.**

* Stable M.N.P versions are tagged vM.N.P and released on github with corresponding uploads to Anaconda Cloud and PyPI as version M.N.P. Stable releases are snapshots and not subject to change.

* After a stable release, the master branch version is M.N.P+1 until the next stable release. Commits to master branch are uploaded to Anaconda Cloud on the "pre-release" label. The github master branch and Anaconda pre-releases are in development and subject to change.

# Best practices

* Never work directly on the master branch in either local or github repos.
* Never `git rebase` any branch that lives on github, master or otherwise.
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
   git checkout -b new_dev_branch
   ```

* Make and test the revisions ... code, pytest.
* When tests pass, git commit on the working branch and push to github.
  * The first time you push, set the tracking branch like so:

    ```git push --set-upstream origin new_dev_branch```

  * After that, when you are on the new_dev_branch, subsequent pushes can use the short form:
 
    ```git push origin```


## On the github and TravisCI website
* Confirm the working branch made it to github.
* Confirm the working branch passes TravisCI tests.

When the development work is done and TravisCI tests pass, make a pull request (PR) to master on github, see next.


# Pull request (PR) to master on github

This step refreshes master with reasonably solid changes and bug fixes between stable releases.

Pull requests to master automatically trigger conda builds and upload to Anaconda Cloud label/pre-release.

The automatic upload to Anaconda Cloud can be disabled by changing the master version number in `__init__.py` to something other than Major.Minor.Patch, e.g., `0.0.7.dev1` and re-enabled by setting it back, e.g., `0.0.7`.

* First, confirm the version numbers in the working branch match master: **__init__.py** and conda **meta.yaml** `{% version = M.N.P %}` are
  identical, strictly numeric Major.Minor.Patch and the Patch number is 1 greater than the latest M.N.P on Anaconda Cloud and PyPI.

* Make the pull request.

* When TravisCI passes, merge or squash merge the pull request, which triggers a TravisCI build.

* After CI build confirm the merge deployed on Anaconda Cloud on label/pre-release. The current git commit hash on github master should match the new `*.tar.bz2` files and the merge commit hash will be in the file name. 

* Confirm the docs deployed on `kutaslab.githubio.com` (this site may take some time to refresh).


# Stable release bumps master version number

Stable versions of master are snapshots. Taking the snapshot freezes that version of master, so the master Major.Minor.Patch version must be incremented immediately after the release.

* Go to the Releases tab and make a new release:
  * For the tag use (exactly) `vMajor.Minor.Patch`,  i.e., the package version preceded by a single lowercase letter `v`, as in `v0.0.2`. 
  * For the description drop the `v`, e.g., just `0.0.2`. 
  * For the release notes, describe the changes.

* Confirm the release passes TravisCI.
* Confirm the new release deployed on Anaconda Cloud on label/main
* Confirm the new docs deployed on `kutaslab.githubio.com` (this site may take some time to refresh).
* Increment the the version number in `spudtr/__init__.py` and `conda/meta.yaml` immediately to one of these according to semantic versioning:

  * Major.Minor.Patch+1
  * Major.Minor+1.0
  * Major+1.0.0 

* Semantic versioning https://semver.org/

  Package versions must have version strings `Major.Minor.Patch` that conform to Python PEP 440 semantic versioning guidelines, where `Major`, `Minor`, 
  and `Patch` are each a sequence of digits without leading 0's.

  Given a version number MAJOR.MINOR.PATCH, increment the:

  MAJOR version when you make incompatible API changes  
  MINOR version when you add functionality in a backwards compatible manner  
  PATCH version when you make backwards compatible bug fixes  

  Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

  Major version zero (0.y.z) is for initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable.