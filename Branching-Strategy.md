Warning, this is my (FA) personal branching strategy - heavily inspired by http://nvie.com/posts/a-successful-git-branching-model - that slightly differs from what we are using here. I will amend it asap but in the meantime it should give an idea of what we want to achieve.

Our branching strategy is outlined below:
![branching strategy](https://github.com/thumbjive/doc/wiki/images/branching_strategy.png)

## Master branch
The master branch is indicated at the top in orange.

* The master branch should always be fully tested and deployable to production.

## Feature branches
Feature branches are indicated in black.

* All work-in-progress development should occur on a feature branch, pushed to github.
* Feature branches should never be deployed to staging or production.
* There should be a 1-to-1 correspondence between a feature branch and the issue it addresses.
* A feature branch should be named according to the issue it addresses using the format: `<issue #>_<description>`
* Once a feature is completed, a pull request initiates the verification and merge process.
* Once a feature has been verified, it can be merged into master for deployment to production.
* Feature branches should be clean up into ideally a single commit  with an interactive rebase before merge.
* Feature merge commits should use the standardized git commit message template.
* After a feature branch has been merged into master, it can be deleted.

## Release branches
Release branches are indicated in green. They're used primarily to support mid-release software patches.
* A release to production should begin by tagging the release on master.
  >  Example:  
  >  release number: 1.0  
  >  branch name: 1.0  
  >  tag: v1.0  
  >  tag comment: Release 1.0  

* After master is tagged, a release branch is created from master.
* Just like master, the release branch should always be fully tested and deployable to production.

## Patch branches

Patch branches are indicated in red.
Patch branches are similar to feature branches in that they follow the same naming convention and similar rules.

### Similarities to feature branches:

* Patch branches should be pushed to Github.
* Patch branches should never be deployed directly to staging or production.
* There should be a 1-to-1 correspondence between a patch branch and the issue it addresses.
* A patch branch should be named according to the issue it addresses, using the format: `<issue #>_<description>`
* Once a patch is completed, a pull request initiates the verification and merge process.
* Patch merge commits should use the same standardized git commit message template as feature branches.
* After a patch branch has been merged, it can be deleted.
* Patch verification steps are the same as feature verification steps.

### Differences from feature branches:

* Instead of branching from master, patch branches are created from the latest release branch.
* Patch branches should be clean up into a single commit with an interactive rebase before merge.
* When a patch is ready to be merged, it's merged to both the master and release branches.
* The tag for a patch is applied to the latest release branch, not master.
* Patches rebase from the latest release branch, not master.
* Instead of deploying master to production, a patch is deployed from the latest release branch.

## Commit message template

All release and patch merge commit messages should use the following template:

> Issue 123: Issue summary
>
> https://github.com/thumbjive/project-name/issues/123
>    
> Description of changes 
> ...
> Description of changes 
