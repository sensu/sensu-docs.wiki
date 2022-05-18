The [Sensu docs site](https://docs.sensu.io/) is published with [Heroku](https://dashboard.heroku.com/).

## Install the `heroku` cli 

The Heroku CLI provides helpful tooling to manage Heroku applications. Please see [Heroku's DevCenter documentation for installation instructions](https://devcenter.heroku.com/articles/heroku-cli).

## Add Heroku buildpacks

To deploy to Heroku, you need to configure the app with buildpacks. The buildpack configuration is persistent and shouldn't need to be modified on a regular basis.

We use a combination of two buildpacks:
* heroku/nodejs
* our own fork of [heroku-buildpack-static](https://github.com/sensu/heroku-buildpack-static.git)

To add the buildpacks, run:

```
heroku buildpacks:add --index 1 heroku/nodejs
heroku buildpacks:add --index 2 https://github.com/sensu/heroku-buildpack-static.git
```

## Publish to Heroku

**NOTE**: You must [install the Heroku CLI](#install-the-heroku-cli) before following these steps.

### Clone the sensu-docs repo

Start with a clean copy of the sensu-docs repo. Make sure you have merged all pull requests whose changes you want to publish.

```
git clone https://github.com/sensu/sensu-docs.git && cd sensu-docs
```

### Add the `heroku` remote

Add the `heroku` git remote to your local check out of the project like so:

```
heroku git:remote -a sensu-docs-site
```

### Publish changes

This project is automatically deployed to docs.sensu.io once changes are merged to `main` branch, through the [sensu-docs-site](https://dashboard.heroku.com/apps/sensu-docs-site) project on Heroku.
Should the need arise to manually update the site, you can use git to push your changes to the `heroku` remote's `main` branch.

```
git push heroku main
```

The staging site for the docs is available at https://docs-staging.sensu.io. Deploying to staging is a manual, as-needed process, great for complex PR reviews and site functionality testing. To deploy to staging, see the [sensu-docs-stage](https://dashboard.heroku.com/apps/sensu-docs-stage) project on Heroku and the [Test the Sensu docs site](https://github.com/sensu/sensu-docs/wiki/Test-the-sensu-docs-site) page in this wiki.

## Test the Sensu docs site

To test changes to the sensu-docs site before publishing, use Heroku to deploy it to https://docs-staging.sensu.io.

1. Create a pull request for the site updates you want to test in the [sensu-docs repo](https://github.com/sensu/sensu-docs).
2. Log in to the [Sensu Heroku apps](https://dashboard.heroku.com/teams/sensu/apps).
3. Click **sensu-docs**.
4. Click **sensu-docs-stage**.
5. Select the **Deploy** tab.
6. Scroll down to the **Manual deploy** section. In the drop-down menu, select the sensu-docs repo branch that includes the pull request you want to test.
7. Click **Deploy Branch**.

Wait for Heroku to run the deploy process. When it is finished, you will see the message "Your app was successfully deployed." with a **View** button. Click the **View** button or open https://docs-staging.sensu.io to view and test your changes on the staging site.

## Heroku slug size

During app deployment, Heroku compiles a [slug](https://devcenter.heroku.com/articles/slug-compiler), essentially a compressed and optimized copy of the app.

Heroku enforces [slug size](https://devcenter.heroku.com/articles/slug-compiler#slug-size) limits (300 MB soft and 500 MG hard).
When your slug size exceeds 300 MB, you will see the following message in the Heroku deployment log:

```
Warning: Your slug size (308 MB) exceeds our soft limit (300 MB) which may affect boot time.
```

We are not near the 500-MB hard limit right now, but we will approach it as we add docs (especially when the web UI diverges among Sensu versions).

To get a list of everything the Heroku slug includes, run:

```
heroku run bash -a sensu-docs-site
```
and then run:

```
du -hs *
```