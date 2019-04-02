### 🚧 docs under construction 🚧

This guide teaches you how to configure a repository to output FABs and the basics of using Linc, including:

- Creating a Linc Site
- Generating preview links
- Linc + Github Pull Request flow

_This guide assumes you already have a Linc account. If you do not have a Linc account you can [create one here](https://app.linc.sh/login)._

## Table of contents

- [Prerequisites](#prerequisites)
- [Configuring a repository](#configuring-your-repository)
- [Creating a site](#creating-a-site)
- [Make a commit](#make-a-commit)
- [Linc Pull Request flow](#linc-pull-request-flow)
- [Merge commit into release branch](#merge-commit-into-release-branch)

## Prerequisites

To start using Linc, please ensure you have:

- Owner permissions for a repository hosted on Github

## Configuring a repository

The first step to getting your repository working on Linc is to configure it to output a [FAB](https://fab.dev/) or Frontend Application Bundle.

To do this, let's begin by creating a simple demo app using `create-react-app`:

```bash
npx create-react-app how-to-linc
cd how-to-linc
```

With our app up and running, we'll go ahead and install `@fab/static` as a development dependency:

```bash
yarn add --dev @fab/static
npm install --dev @fab/static
```

Next, add a couple of scripts to your `package.json`:

```diff
  "scripts": {
    "build": "[your existing build step]",
+   "build:fab": "npm run build && npm run fab:compile",
+   "fab:compile": "fab-static [dirname]",
  },
}
```

_NOTE: Replace `dirname` with wherever your built files live (`build` for Create React App & friends, `public` for Gatsby, `dist` for some others)_

We've added two scripts here, `fab:compile` which runs the `fab-static` builder, and `build:fab` that builds the project first. Most of the time, and especially when you're using a FAB-enabled platform like [linc.sh](https://linc.sh/), you'll mostly run `build:fab`, but having a separate `fab:compile` step can be handy as you set things up.

You can test it out by running:

```bash
npm run build:fab
```

Once this is complete, you should have a `fab.zip` file (and a `.fab` directory with a bunch of build files). Those don't need to be checked in to your repository, so you can add them to your `.gitignore` file with this one-liner:

```bash
echo "
.fab
fab.zip" >> .gitignore
```

If you want to spin up your fab.zip file locally, you can use `@fab/serve`. You can either install it globally:

```bash
yarn global add @fab/serve
npm install --global @fab/serve

fab-serve fab.zip
```

Or use the awesome npx (which is bundled with NodeJS) to run a command-line NPM package without needing to install it:

```bash
npx @fab/serve fab.zip
```

You should see your app running on http://localhost:3000!

_Note: this process will add one file `fab.zip` and one directory `.fab` into your project._

## Creating a site

Now that your repository is correctly configured, jump over to the [_Create a Site_](https://app.linc.sh/new/site) page on Linc. Here you can create a new frontend project or _Site_ from your repository.

Select your repository from the list of available repositories:

![create new Linc site - part 1](images/linc/new_site_1.png)

If you can't find your repository, you may need to [update your Linc Installation](https://github.com/apps/linc/installations/new) to include the missing repository.

Once you select a repository, you will be redirected to a partially pre-filled form:

![create new Linc site - part 2](images/linc/new_site_2.png)
Here, you can specify your repository's `release branch` as well as the file path to the repository's `package.json`.
By default, Linc assumes the repository's `release branch` is `master` and that the `package.json` is located at the root of your project: `/package.json`. Feel free to override these values to whatever you like.

Once you're done, go ahead and give your site a name. Site names are used in preview links, so it's advisable to pick something fairly short and memorable.

Go ahead and click `save`. You will be redirected to the site overview page for your newly created site:

![site overview](images/linc/site_overview_0.png)

## Make a commit

Now that our site is set up, new commits to our site will automatically appear under the _Recent Commits_ section of our site overview page. Linc automatically attempts to generate a FAB from a new commit and deploy the FAB to shareable preview links.

Let's see this in action by creating a new branch on our `how-to-linc` repository called `linc-setup-demo`.

Edit the background color of `App-header` in `src/App.css` to `DarkMagenta`:

```diff
.App-header {
- background-color: #282c34;
+ background-color: DarkMagenta;
  ...
}
```

Commit this change to the `linc-setup-demo` branch with the message '_Change header color to dark magenta_', then push the branch up to your remote repository.

The site overview should now live update with a new commit:

![site overview - first commit](images/linc/site_overview_first_commit.png)

After a few minutes, Linc has generated a FAB from the new commit and deployed it to a preview link:

![site overview - first commit success](images/linc/site_overview_first_commit_success.png)

Click the blue preview link icon to view a live preview of the commit, or click [here](https://how-to-linc-d72510797-production.linc-preview.sh/):

![preview link - first commit](images/howToLinc/first_commit.png)

Looks good! Now that we're confident with the change, let's open a pull request in Github to merge the `linc-setup-demo` branch.

## Merge commit into release branch

Once the pull request is open Linc bot will automatically post a comment to the pull request page:

![preview link - first commit](images/howToLinc/pull_request_linc_integration.png)

Here, Linc bot's comment includes direct links to the preview deployment we just viewed, making it easy for reviewers to preview the changes for themselves.

Merge the branch and jump over your Linc site overview:
![preview link - first commit](images/linc/post_merge.png)

We can see `linc-setup-demo` has been successfully merged into `master` (our designated release branch), and now we now have an active release as well because commits to our release branch are automatically released. Our site doesn't have any release configuration yet so right now our FAB is only being released to a Linc trial domain like the following:

`<SITENAME>.linc-trial.sh`

You may have noticed the new commit to `master` appeared to build, test and deploy instantly. Linc only generates a new FAB for a given commit if the folder structure and file contents of your project is meaningfully different at the time of the commit. Since our `linc-setup-demo` branch was up to date with the `master` branch when we merged it, the new head commit on the `master` branch necessarily has the same folder structure and file contents as the head commit on `linc-setup-demo`. Because Linc has already generated a FAB from the head commit on `linc-setup-demo`, Linc can simply reuse this FAB for the new head commit on `master`.

This section covered the basics of configuring a frontend repository to output FABs, creating a Linc Site from a configured repository, and the basic flow around generating and previewing FABs with Linc.

In the next section we'll cover setting up and using [Environments](Environments).
