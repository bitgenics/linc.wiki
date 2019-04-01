# Welcome to the Linc wiki!


## Table of contents

- [What is Linc?](#what-is-linc?)
- [FABs](#fabs)
- [What is a Frontend Application](#what-is-a-frontend-aplication)
- [Why a new bundle format?](#why-a-new-bundle-format?)
- [FABS and Linc](#fabs-and-linc)
- [FABs from commits](#fabs-from-commits)

![screenshot of Linc](images/linc/site_overview_busy.png)

## What is Linc?

Linc is a Continuous Integration platform for generating and releasing [FABs](https://fab.dev/), combining the portability of the FAB format with the utility and version control of git.

## FABs

FABs, or _Frontend Application Bundles_, are a compile target for frontend applications.

They unify static sites, single page applications (SPAs) as well as server-rendered JavaScript UIs in one bundle format, allowing instant deployment to a wide range of hosting platforms.

FABs are designed to fill a gap between existing options for frontend application deployment and hosting environments. Usually, you have a choice between a static site host, which prevents you from having any active server-side components, or a more traditional web app host designed for hosting backends.

While deploying frontend apps to backend-centric hosts works reasonably well, it misses a crucial aspect of frontend web development—_iteration speed_. UI development benefits greatly from rapid prototyping and feedback, and since frontend apps, having no direct dependencies on databases or filesystems, can be cloned & deployed freely, backend-centric workflows can feel overly constrained.

As such, static site hosting has grown in popularity among the frontend application community, and static site generators along with them. But there are many reasons why it's preferable or even essential to include a server-side component in your application, which these projects can't take advantage of without fundamentally changing how they build & deliver their app.

**_Frontend Application Bundles_** are the container format that work equally well for fully-static through to full server-rendered frontend apps, making your choice of technology independent from your choice of hosting.

In essence, FABs provide portability between various build toolchains like create-react-app, Gatsby and Next.js and runtime environments like AWS Lambda, CloudFlare Workers, NodeJS and more.

## FABs and Linc

Linc is a Continuous Integration platform built around FABs. It integrates with Github repositories of your choice. When you push changes to a Github repo configured to output a FAB, Linc builds, tests and deploys a FAB to a designated runtime environment automatically. 

Linc also integrates with your Github Pull Requests, providing build status updates and instantly deployed copies of your frontend application talking to one or more backends.

## When does Linc generate a FAB?

In order for Linc to generate a FAB

Linc generates FABs from commits with a unique `tree_id`. A `tree_id` is a [SHA-1](https://en.wikipedia.org/wiki/SHA-1) hash of the folder structure and file contents of your codebase at the time of a commit. A new commit with a unique `tree_id` will always trigger Linc to generate a new FAB.

## From commit to release with Linc

The lifecycle for generating a FAB from a commit consists of the following steps:

1. **BUILD** - Linc `git clones` the head commit version of your repository from a code push event, installs any required dependencies and then runs the `build:fab` script in your project's `package.json` in order to generate a [FAB](Core-Concepts#fabs-and-linc).

2. **PREVIEW DEPLOYMENT** - If Linc successfully compiled a FAB, it will automatically provide preview deployments of the FAB through the Linc interface and in Github Pull Requests.

3. **TEST** - After successfully generating a FAB, Linc will execute the `test` script in your project's `package.json` to run any unit tests you may have. FABs that do not pass all provided tests will not be released - only FABs that pass all provided tests are candidates for release.

4. **RELEASE** - FABs generated from commits to your `release branch` that pass all provided tests are automatically released to any [designated infrastructure](Releasing#deployment-configuration). FABs generated from commits to branches other than your `release branch` are not released.


## Where do I go from here?

[Setup](Setup)

[Environments](Environments)

[Releasing](Releasing)