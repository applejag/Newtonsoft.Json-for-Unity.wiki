## Overview

Here at Newtonsoft.Json-for-Unity, we're following a concept similar to the
git-flow pattern. However, we handle many <abbr title="Long Time Support">LTS</abbr> releases of
old versions. Major bug fixes may need to be applied on all or some major
releases. At the same time we have new releases with changes from the origin
repository [JamesNK/Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json)
to create brand new packages out of.

Major differences between our branch workflow and true git-flow:

- We have multiple "master" branches. One main and multiple LTS branches.
- We have no intermediate "develop" branch.

This is better explained below.

## Table of content

- [Overview](#overview)
- [Table of content](#table-of-content)
- [Recommended reading](#recommended-reading)
- [All our branch types](#all-our-branch-types)
- [LTS branches](#lts-branches)
  - [Motivation](#motivation)
  - [What it means for contributors](#what-it-means-for-contributors)
- [Work on release branch](#work-on-release-branch)
  - [Ensure pull request](#ensure-pull-request)
  - [When done with release](#when-done-with-release)
- [Create a feature branch](#create-a-feature-branch)
  - [Use tracking feature issues](#use-tracking-feature-issues)
  - [When done with feature](#when-done-with-feature)
- [Merging changes from JamesNKs repo](#merging-changes-from-jamesnks-repo)
  - [Prerequisites](#prerequisites)
  - [Procedure](#procedure)
- [Deploying changes to multiple branches, tips and tricks](#deploying-changes-to-multiple-branches-tips-and-tricks)

## Recommended reading

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

- [About the versioning](About-the-versioning.md) used here in
  Newtonsoft.Json-for-Unity, a page here on this wiki.
- [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow),
  excellent git-flow guide made by Atlassian.
- This page.

## All our branch types

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

### Master branch <!-- omit in toc -->

Format: `master`

Always most up-to-date **released** version of Newtonsoft.Json-for-Unity.

### LTS branch <!-- omit in toc -->

<sub>Format: `lts/{major}`  
Example: `lts/12`</sub>

Most up-to-date **released** version of a <abbr title="Long Time Support">LTS</abbr>
 release of Newtonsoft.Json-for-Unity.

### Release branch <!-- omit in toc -->

<sub>Format: `release/{version}`  
Example: `release/12.0.101`</sub>

Preparation for a new release of Newtonsoft.Json-for-Unity that merge back into
the master branch or a LTS branch.

### Feature branch <!-- omit in toc -->

<sub>Format: `feature/{release}/{kebab-cased-feature-name}`  
Example: `feature/12.0.101/fix-ci-build`</sub>

Addition or fixes that merge back into a release branch. Branch name should
contain a short name in [kebab-case](https://en.wikipedia.org/wiki/Kebab_case) identifying the feature.

### Merge branch <!-- omit in toc -->

<sub>Format: `feature/{jillejr-version}/merge-{jamesnk-version}`  
Example: `feature/12.0.101/merge-12.0.1`</sub>

Merge from JamesNK/Newtonsoft.Json that merge back into a release branch.

## LTS branches

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

### Motivation

Newtonsoft.Json-for-Unity provides support for not only the latest version of
Newtonsoft.Json because users and many third-party-libraries depend on lower
versions of Newtonsoft.Json. For the most part, version 10.x.x and 11.x.x, and
recently 12.x.x is getting very popular. Soon with the release of 13.x.x there
will be a big problem with users depending on old versions being left out and
unable to use the package.

### What it means for contributors

Each bugfix related to the package itself (such as a misconfigured Assembly
Definition, or addition of a new key in the package.json used by
<abbr title="Unity Package Manager">UPM</abbr>, et. al) needs to be rewritten
for each major version of Newtonsoft.Json-for-Unity. Meaning the changes needs
to ultimately (but indirectly) be applied to the master and LTS branches.

## Work on release branch

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

You need a release branch to work on and you cannot push to master. Here's how
to make sure you're doing it right:

<img src="../images/branch-graph.png" alt="example branches graph" align="right" />

_Version 12.0.101 & 12.0.102 are used purely as examples._

- If 12.0.101 is already released, i.e. it's already merged: increase the minor
  version (12.0.101<em>+1</em>, giving 12.0.10**2**) and create a new release
  branch  
   [**`release/12.0.102`** based on **`master`**]

- If 12.0.101 is a brand new development: create a new release branch  
   [**`release/12.0.101`** based on **`master`**]

- If 12.0.101 is currently under development, i.e. there already exists a
  non-merged branch, then create no new release branches  
   [use existing **`release/12.0.101`**]

Same rules apply for <abbr title="Long Time Support">LTS</abbr> branches, but use the branch **`lts/12`**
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

## Create a feature branch

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

Once you have a release branch acquired, create a feature branch based on the
release branch.

Feature branches should be short lived and focused on a single problem it solves.
This can be a new feature, a bug fix, or writing some documentation.

### Use tracking feature issues

Consider making a GitHub issue tracking the feature, with the following
checklist included in the description:

```md
## Status

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

- [ ] Applied to `master`
- [ ] Applied to `lts/11`
- [ ] Applied to `lts/10`
- [ ] Applied to `lts/9`
- [ ] Applied to `lts/8`
```

And mark the checkboxes along the development of the feature.

### When done with feature

- Update the [/CHANGELOG.md](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/blob/master/CHANGELOG.md)
  file in the repository to include your changes.
- Merge your branch into the release branch. Allowed to be done manually.
- Delete the feature branch.
- Add a changelog line in the release PR description.

## Merging changes from JamesNKs repo

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

What will be a very common workflow is to merge the changes for a new version of
the official JamesNK/Newtonsoft.Json package into this package so it can be
deployed with the identical changes.

### Prerequisites

- New deployment of JamesNK/Newtonsoft.Json, let's say 12.0.3 for arguments sake.
- A release branch **`release/12.0.301`**

### Procedure

1. Create a merge branch from the release branch **`release/12.0.301`**  
   The feature branch rules apply here.

   ```sh
   $ git checkout release/12.0.301
   $ git pull
   $ git checkout -b feature/12.0.301/merge-12.0.3
   ```

2. Pull changes from the tag `12.0.3` of the JamesNK/Newtonsoft.Json repo.

   ```sh
   $ git pull https://github.com/JamesNK/Newtonsoft.Json.git 12.0.3
   ```

3. Resolve merge conflicts. This is best done manually.

   - Some files has been change so much, or even removed (such as all /Build/\*
     files), that it is troublesome to distinguish how to resolve the merge.

     It is then recommended to look at the original changes on JamesNKs repository
     to see what changes were made relative to his own repository. Example hotlink:

     <https://github.com/JamesNK/Newtonsoft.Json/compare/12.0.2...12.0.3>

   - Each merge conflict has to be reviewed manually. It is very important to
     preserve JamesNKs code base mixed with the changes needed for the Unity
     deployment.

4. Push this feature branch and create a pull request into the release branch.
   Example hotlink:  
   <https://github.com/jilleJr/Newtonsoft.Json-for-Unity/compare/release/12.0.301...feature/12.0.301/merge-12.0.3>

5. Include the JamesNK/Newtonsoft.Json changelog in pull request description. Can
   be found from the release. Example hotlink:  
   <https://github.com/JamesNK/Newtonsoft.Json/releases/12.0.3>

6. Update the /CHANGELOG.md & release pull request, adding the changelog from
   the JamesNK/Newtonsoft.Json release. This should be added as an follows:

   ```md
   <!-- add to the top of CHANGELOG.md -->

   ## 12.0.301

   - Merged changes from [JamesNK/Newtonsoft.Json version `12.0.3`][json.net-12.0.3]

   <!-- add to the bottom of CHANGELOG.md -->

   [json.net-12.0.3]: https://github.com/JamesNK/Newtonsoft.Json/releases/12.0.3
   ```

5. Done!

## Deploying changes to multiple branches, tips and tricks

<sup>[&uarr; Back to table of content.](#table-of-content)</sup>

Important knowledge of how to master, considering all these branches
that all want to be up-to-date.

To make life easier, there are some git utilities that comes in handy.
Here are some of my favorites. These examples only show a few features
of each command, but enough to get started with them.

### \$ git cherry-pick <!-- omit in toc -->

Cherry-picking takes changes from some existing commit(s), and
applies only their diffs on the working tree, not the entire
history of said commit(s).

<https://git-scm.com/docs/git-cherry-pick>

```sh
# Applies changes made by the commit d127c96, to current branch,
# creating a new commit
$ git cherry-pick d127c96

# Applies changes from a range, since 040154d (exclusive) up until c550918 (inclusive),
# recording a new commit for each commit in the input range
$ git cherry-pick 040154d..c550918

# Applies changes from a range, since 040154d (inclusive) up until c550918 (inclusive),
# recording a new commit for each commit in the input range
$ git cherry-pick 040154d^..c550918
```

### \$ git stash <!-- omit in toc -->

Stashes are like commits, but don't belong to a branch and can therefore
be used to get code changes across branches. They are only saved locally
and cannot be pushed to the repository.

<https://git-scm.com/docs/git-stash>

```sh
# Moves your unstaged & uncomitted changes to a new stash
# These two commands are equivalent
$ git stash
$ git stash push

# Same as above, but also stashes untracked (new) files
# These four commands are equivalent
$ git stash --include-untracked
$ git stash -u
$ git stash push --include-untracked
$ git stash push -u

# Reverse of push. Applies the changes in the most recent stash on
# the working tree and removes that stash if applied without conflicts
$ git stash pop

# Same as pop, but does not remove the stash
$ git stash apply

# Shows a list of stashes
$ git stash list
```
