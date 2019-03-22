# WORK IN PROGRESS

# Core concepts for beginners

- [Frontend Application](#frontend-application)
- [FABs](#fabs)
- [Continuous Integration](#continuos-integration)

Welcome to the Linc wiki! This page contains a list of terminology used throughout Linc.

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

When it comes to generating FABS, FABS are merelycompile targets of your code, and if your code changes in a meaningful way, then Linc needs to generate a new FAB. It's for this reason that Linc will only attempt to generate a FAB from a commit _if_ that commit has a unique tree ID.

One thing to note however, is that two unqiue tree IDs can result in the same FAB. If you were to edit a file that doesn't end up compiled into a FAB, such as a README file, then if committed, this change would result in commit with a unique tree ID that would generate a FAB that which is identical to a FAB generated from the preceding commit. In this case, Linc will still attempt to build this new commit and generate a `fab.zip` file. This file would subsequently be hashed and Linc would then detect this hash is a duplicate of an existing has and simply discard the file.

Because of the way Linc generates FABs, this can result in some seemingly strange behaviour. For example, merging a given branch into into your release branch may result in what appears to be the intanstaneous genertion of a FAB.

## Continuous Inegration

Continuous Integration (CI) is the practice of integrating small, incremental code changes into a shared repository several times a day.

CI's main aim is to curtail integration problems that arise from infrequent integrating of large code changes.

## CI Automation:
