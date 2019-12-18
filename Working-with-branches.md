Here at Newtonsoft.Json-for-Unity, we're following a concept similar to the
git-flow pattern. However, we handle many LTS (Long Time Support) releases of
old versions. Major bugfixes may need to be applied on all or some major
releases. At the same time we have new releases with changes from the origin
repository [JamesNK/Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json)
to create brand new packages out of.

Major differences between our branch workflow and true git-flow:

- We have multiple "master" branches. One main and multiple LTS branches.
- We have no intermediate "develop" branch.

This is better explained below.

## Recommended reading

- [About the versioning](About-the-versioning.md), the page here on this wiki.
- [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow),
  excellent git-flow guide made by Atlassian.
- This page.

## Work on release branch

> Release branches follow the format `release/{version}`
>
> - where {version} is the version of the release this release branch will deploy.

You need a release branch to work on and you cannot push to master. Here's how
to make sure you're doing it right:

<img src="images/branch-graph.png" align="right" />

*Version 12.0.101 & 12.0.102 are used purely as examples.*

- If 12.0.101 is already released, i.e. it's already merged: increase the minor
  version (12.0.101<em>+1</em>, giving 12.0.10**2**) and create a new release
  branch  
  [**`release/12.0.102`** based on **`master`**]

- If 12.0.101 is a brand new development: create a new release branch  
  [**`release/12.0.101`** based on **`master`**]

- If 12.0.101 is currently under development, i.e. there already exists a
  non-merged branch, then create no new release branches  
  [use existing **`release/12.0.101`**]

Same rules apply for LTS branches, but use the branch **`lts/12.x.x`**
instead of **`master`** when following the rules.

⚠ Never base a release branch (`release/*`) on another release branch!
This would create excessive merging to be required.

### Ensure pull request

> Pull request should be named in the format "Release {version}"
>
> - where {version} is the version of the release this release branch will deploy.

There should be a pull request connected to each release. This PR should live
during the entire lifetime of the release branch.

This PR should point at the base branch for this release, such as **`master`**.
Here's a hotlink creating such a PR from **`release/12.0.101`** to
**`master`**:

<https://github.com/jilleJr/Newtonsoft.Json-for-Unity/compare/master...release/12.0.102>

### When done with release

Let's say the new 12.0.102 is packed with new features. The PR is ready. All
tests passes.

It's simple: PRESS THE MERGE BUTTON!
The build script will handle deployment and tagging and such. Sit back, relax.

## Create a feature Branch

> Feature branches follow the format `feature/{version}/{title}`
>
> - where {version} is the version of the release this feature branch is based on,
> - where {title} is a short title in [kebab-case](https://en.wikipedia.org/wiki/Kebab_case)
  describing the feature.

Once you have a release branch acquired, create a feature branch based on the
release branch.

Feature branches should be short lived and focused on a single problem it solves.
This can be a new feature, a bug fix, or writing some documentation.

### When done with feature

- Update the [/CHANGELOG.md](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/blob/master/CHANGELOG.md)
  file in the repository to include your changes.
- Merge your branch into the release branch. Allowed to be done manually.
- Delete the feature branch.
- Add a changelog line in the release PR description.

## Merging changes from JamesNKs repo

//todo
