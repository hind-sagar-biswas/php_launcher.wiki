# Getting Started

Well, what are we waiting for, let's get started with getting started.

## Prerequisites

1. PHP installed and in `PATH`
2. `composer` installed
3. [PHP Launchpad](https://github.com/hind-sagar-biswas/php_launchpad/) downloaded *[better if added to path]*

## Installation

To install/setup a `php_launcher` project, we need to download [PHP Launchpa](https://github.com/hind-sagar-biswas/php_launchpad/). There is both CLI and GUI tool available for it in [Releases](https://github.com/hind-sagar-biswas/php_launchpad/releases). Recommended version for it is `>=2.0.0`. For now we'll proceed with CLI tool. The details of it are in the README.md of the repo. For now, let's learn the basics.

After downloading and extracting the tool from github, we need to add it to the `PATH`.

Now we can access it via `php-launchpad` command.

Run `php-launchpad -h` to get help.

## Creating new Project

So let's say, we create a new php_launcher named test_project project in /path/to/htdocs/ folder, then all we need to do is to:

```shell
cd /path/to/htdocs/
php-launchpad test_project
```

This will setup a new project as `/path/to/htdocs/test_project/`.

## Launching the project

To launch the project (*BTW, this does not mean to launch a server, it means to making it ready to be served*) go to the project folder from Terminal and run `php launch`

So in our case,

```shell
cd /path/to/htdocs/test_project/
php launch
```

This will run the launch script and guide you through a bunch of steps. It will ask you for the followings:

1. **App Name:** The name of the App you are developing which'll aLso show up as Title of the website.