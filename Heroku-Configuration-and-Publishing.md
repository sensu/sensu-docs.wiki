## Install the `heroku` cli 

The Heroku CLI provides helpful tooling to manage Heroku applications. Please see [Heroku's DevCenter documentation for installation instructions](https://devcenter.heroku.com/articles/heroku-cli).

## Heroku Configuration Details

### Buildpack

In order to deploy to Heroku, we need to configure our app with one or more buildpacks. The buildpack configuration is persistent and shouldn't need to be modified on a regular basis.

We use a combination of two build packs:
* heroku/nodejs
* our own fork of [heroku-buildpack-static](https://github.com/sensu/heroku-buildpack-static.git)
```
heroku buildpacks:add --index 1 heroku/nodejs
heroku buildpacks:add --index 2 https://github.com/sensu/heroku-buildpack-static.git
```

### Using our Material Theme

While there is a themes folder included in Hugo, the buildpack we use for Heroku deployment needs us to link the github repo in a `.hugotheme` file in the root directory. Since we're using the Material Theme, our file will only contain:
```
https://github.com/digitalcraftsman/hugo-material-docs
```

Add this file to git and push to Github and Heroku.

### Updating the Base URL

Update the first line in the `config.toml` file
```
baseurl = "https://sensu-docs-site.herokuapp.com/"
```

## Publishing to Heroku

## Add the `heroku` remote

Assuming you have Heroku's cli installed and the app created, add the `heroku` git remote to your local check out of the project like so:

```
heroku git:remote -a sensu-docs-site
```

## Publishing Changes

This project uses [Travis CI Deployment for Heroku](https://docs.travis-ci.com/user/deployment/heroku/) to publish changes automatically once they are merged to the `master` branch.

Should the need arise to manually update the site, you can use git to push your changes to the `heroku` remote's `master` branch.

```
git push heroku master
```