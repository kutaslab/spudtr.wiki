# Adding a feature

## Best practices

> * Never work directly on the master branch in either local or github repos.
> * Never `git rebase` any branch that lives on github, master or otherwise.
> * Never use git tags beginning with the letter `v` unless releasing a version.

> * Always work on local branches and `git push origin` the changes to github.
> * Always do your main debugging and testing on working branches. Once a pull request is started, changes should only be to fix issues with TravisCI, conda build, packaging, and deployment issues on TravisCI and Anaconda Cloud.


# Development Phase

## 1. On local

* Start a new working branch from the current master branch. It is usually a good idea to first sync the local repo with github master branch (with local changes added on through `--rebase`) like so:

   ```
   git checkout master
   git pull origin master --rebase
   ```
   Then create the new development branch from the updated local master

   ```  
   git branch 0.0.2.dev0
   git checkout 0.0.2.dev0
   ```

* Increment and commit the `.devN` version number in `__init__.py` and `conda/meta.yaml` according to semantic versioning and PEP guidelines (see below).
* Make the revisions ... code-pytest-commit, code-pytest-commit, ... on the working branch
* Push the working branch to github, the first time like so

    ```git push --set-upstream origin 0.0.2.dev0```

  Subsequent pushes can be like so
 
    ```git push origin```


## 2. On github and TravisCI
* Confirm the working branch made it to github 
* Confirm the working branch passes TravisCI tests

## 3. repeat 1. and 2. until the development work is done and TravisCI tests pass

# Release Candidate Phase

## 4. on Local
* Make a new release candidate (`rc`) branch `N.N.Nrc0`, e.g., 
* Bump the source code version strings to the new release version number, strictly `Major.Minor.Patch`, for instance `0.0.2` not `0.0.2.dev2` or `0.0.2rc3`.
* Commit the version numbers with a release message like so

    ```git commit -m "release N.N.N"```

* push the release candidate branch to github

## 5. on github and TravisCI
* Confirm the release candidate made it to github
* Confirm the release candidate passes TravisCI

# Release Phase

## 6. On github and TravisCI

* Pre-release eyeball checks:
    * Confirm in the source that the package **__init__.py** and conda **meta.yaml** `{% version = Major.Minor.Patch %}` versions are 
      identical, strictly numeric Major.Minor.Patch and incremented appropriately relative to the latest release. See below 
      for the version scheme. 
    * Confirm that there is no version of the package in the kutaslab channel on Anaconda Cloud with the same 
      Major.Minor.Patch.
    * Confirm that there is no version of the package in the kutaslab channel on PyPI with the same Major.Minor.Patch.

* Make a pull request to the master branch.
* Confirm TravisCI passes, merge the release candidate into master and close the pull request.
* Go to the Releases tab and make a new release. For the tag use (exactly) `vMajor.Minor.Patch`,  i.e., the package version preceded by a single lowercase letter `v`, as in `v0.0.2`. For the description drop the `v`, e.g., just `0.0.2`. Add release notes as appropriate.

* Confirm the release passes TravisCI.
* Confirm the new release deployed on Anaconda Cloud.
* Confirm the new docs deployed on `kutaslab.githubio.com` (this site may take some time to refresh).

# Semantic version scheme

Package versions must have version strings Major.Minor.PatchSegment that conform to Python PEP 440 semantic versioning guidlines, where `Major`, `Minor`, and `Patch` are each a sequence of digits without leading 0's and the Segment is (strictly ordered) `.devN`, `aN`, `bN`, `rcN`, for development, alpha, beta, and release candidate versions respectively.

## Example: Current release tag: `v0.3.0`

### Patch/bugfix: make a new working branch and bump the patch number 0.3.0 -> 0.3.1

| git working branch  | version strings in source | description |
|------               | --------------            | ----------- |
| bugfix47       | 0.3.1                     | new branch, work in progress  |
| bugfix47       | 0.3.1                     | work in progress: patch-test-commit, patch-test-commit, ..., done|
| bugfix47       | 0.3.1                     | git push origin, Travis passes, pull request on github |

### New feature and/or change in usage.

Make a new working branch, bump minor version and use the `.devN` (`aN`, `bN`, if needed) and, `rcN` version tags to make it clear this is work in progress.

| git working branch  | version strings in source | description |
|------               | --------------            | ----------- |
| 0.4.0.dev0          | 0.4.0.dev0                | new branch, dev work underway |
| 0.4.0.dev0          | 0.4.0.dev0                | dev-test-commit-push, dev-test-commit-push, ... |
| ...                 | ...                       | ... |
| 0.4.0.dev3          | 0.4.0.dev3                | dev done, release candidate ready for the master branch |
| 0.4.0rc0            | 0.4.0                     | new branch, set the release version string, commit with msg "release 0.4.0" |
| 0.4.0rc0            | 0.4.0                     | git push origin, Travis passes, github pull request |
