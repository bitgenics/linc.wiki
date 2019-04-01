Welcome to the Linc wiki! This page contains a list of terminology used throughout Linc.

- [Frontend Application](#frontend-application)
- [FABs](#fabs)
- [Commit lifecycle](#commit-lifecycle)

## Frontend Application

The term Frontend Application encompasses a wide range of modern web projects, from purely static sites with no client-side JS, to entirely client-rendered apps hitting an API, or those with a significant server-side-rendering component. But they are defined in opposition to a more traditional "backend" application, which may emit HTML across the wire as well, but usually has a persistent server, with direct connections to databases and a local filesystem.

This is synonymous with some of the more common web app development methodologies in the React/Angular/Vue/Ember ecosystems—a self-contained single-page-app, potentially pre-rendered or server-rendered, talking to a separate backend app or collection of services via HTTP.

## FABs

FABs, or _Frontend Application Bundles_, are a compile target for frontend applications.

They unify static sites, single page applications (SPAs) as well as server-rendered JavaScript UIs in one bundle format, allowing instant deployment to a wide range of hosting platforms.

https://github.com/fab-spec/fab

## FABs and Linc

Linc is primarily a tool for generating and releasing FABs. In most cases, Linc will attempt to generate a FAB from a new commit, but not all commits will result in a new FAB.

Every commit is tagged with a unique SHA-1 hash called a commit SHA. The SHA is a fingerprint of the the entire working directory of a git repository at a point in time, including all its files and folders as well as the repository's Git meta data (such as its' Git history).

Along side this, every commit is tagged with a tree ID which is also a SHA-1 hash. The tree ID is a fingerprint of just the folder structure and file contents of a git repository at a point in time, _excluding_ Git metadata. Because it is possible to make a commit without changing the folder structure and file contents of a repository, the tree ID can be used as a more reliable indicator of changes to the _code_ in within a repository than the commit SHA alone.

## Commit lifecycle

Linc listens for code push events on your repository and will automatically attempt to generate a FAB from the head commit of a given code push.

The commit lifecycle consists of the following steps:

1. **BUILD** - Linc `git clones` your repository, installs any required dependencies ant then runs the `build:fab` script in your project's `package.json` in order to generate a [FAB](Core-Concepts#fabs-and-linc).

2. **PREVIEW DEPLOYMENT** - Linc will always automatically provide preview deployments of the FAB generated during the **BUILD** step of a given commit.

3. **TEST** - Having git cloned your project during the **BUILD** step, Linc executes the `test` script in your project's `package.json` to run any unit tests you may have. FABs that do not pass all provided tests will not be released - only FABs that pass all provided tests are candidates for release.

4. **RELEASE** - If you made a commit to your designated `release branch` and if Linc successfully generated a FAB that passes all provided tests, Linc will automatically release the FAB to any infrastructure defined in the deployment configuration section within your site's settings page. FABs generated from commits to branches other than your `release branch` are not released.
