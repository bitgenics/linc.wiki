# Welcome to the Linc wiki!

![screenshot of Linc](images/linc/site_overview_busy.png)

## Table of contents

- [What is Linc?](#what-is-linc?)
- [What are FABs?](#what-are-fabs?)
- [What does Linc do?](#what-does-linc-do?)
- [Start using Linc](#start-using-linc?)

## What is Linc?

Linc is a Continuous Delivery platform designed for frontend applications. Linc provides shareable preview links for every commit, testing of any version with any environment as well as automatic releasing.

## Prerequisites

- Repository that can output **FABs**

## What are FABs?

FABs, or _Frontend Application Bundles_ are a compile target for frontend applications.

FABs provide portability between various build toolchains like create-react-app, Gatsby and Next.js and runtime environments like AWS Lambda, CloudFlare Workers, NodeJS and more. FABs allow for decoupling of your code and your configuration. This allows you to run the same code against multple backends.

See the <a href="https://fab.dev/" target="\_blank" rel="noopener noreferer">FAB docs</a> for more info.

## What does Linc do?

When you push changes to a Github repository configured to output a FAB, Linc automatically builds and tests your code, deploying a bundle to shareable preview links. Every bundle can be run against any backend environment. Commits to your release branch are automatically released. Linc also integrates with your Github Pull Requests, providing build status updates and instantly deployed copies of your frontend application talking to one or more backends.

## Start using Linc

- [Setup](Setup) - Configuring a repository to output FABs and generating preview links with Linc.
- [Environments](Environments) - Setting up environments so you can run any version of your code multiple backend environments.
- [Releasing](Releasing) - Setting up deployment configuration to automatically release to a given runtime environment.
