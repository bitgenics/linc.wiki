# WORK IN PROGRESS

# Environments

An environment is a set variables that can be injected into your [FAB](https://fab.dev/) at runtime. These variables are injected into `window.FAB_SETTINGS` before the rest of your app code is executed, ensuring these variables will always be available by the time your app boots. These variables can override your [production settings](https://fab.dev/packages/fab-static#environment-variables) and can be used to handle things like:

- Different API URLs for staging/testing/production backends
- API keys for third-party services that might be different, such as testing/live payment integrations
- Features that may be turned on or off depending on the environment

Creating Environments is handled in a dedicated Environments tab on the Site config:
![image of environments page on Linc](images/linc/environments_01.png)
Here you can define an arbitrary number of environments and associated environment variables.

See the [FAB docs](https://fab.dev/packages/fab-static#accessing-environment-variables-at-runtime) for more information on accessing environment variables at runtime.
