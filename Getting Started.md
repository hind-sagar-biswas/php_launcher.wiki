# Getting Started

Well, what are we waiting for, let's get started with getting started.

## Prerequisites

1. PHP installed and in `PATH`
2. `composer` installed
3. [PHP Launchpad](https://github.com/hind-sagar-biswas/php_launchpad/) downloaded *[better if added to path]*

## Installation

To install/setup a `php_launcher` project, we need to download [PHP Launchpad](https://github.com/hind-sagar-biswas/php_launchpad/). There is both CLI and GUI tool available for it in [Releases](https://github.com/hind-sagar-biswas/php_launchpad/releases). Recommended version for it is `>=2.0.0`. For now we'll proceed with CLI tool. The details of it are in the README.md of the repo. For now, let's learn the basics.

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
2. **App Roote:** Basically if the app is in a sub dir in the server. So, what it means is let's say, our app is in `/htdocs/test_project/` and `htdocs` is the root of our server, then to access the app, our url will be `url.com/test_project/`. So `/test_project` is the app root. But if you have the project in root of the server, it would be `/`. But don't worry you can always change the values as required later.
3. **App Url:** It's what it says. Since we are currently working locally, the default would be `http://localhost`
4. **Debug Mode**
5. **Router System:** For now let's leave it as default, we'll learn more later.
6. **Database Host**
7. **Database Username**
8. **Database Name**
9. **Database Password**

And now we're ready to view the site on `http://localhost/test_project/` if we start the server.
