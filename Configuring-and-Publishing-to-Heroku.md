# Configuring and Publishing to Heroku

## Install the `heroku` cli 

The Heroku CLI provides helpful tooling to manage Heroku applications. Please see [Heroku's DevCenter documentation for installation instructions](https://devcenter.heroku.com/articles/heroku-cli).

## Heroku Configuration Details

### Buildpack

In order to deploy to Heroku, we need to set a buildpack as well. The buildpack configuration is persistent and shouldn't need to be modified on a regular basis.

We use [this one by roperzh](https://github.com/roperzh/heroku-buildpack-hugo.git)
```
heroku buildpacks:set https://github.com/roperzh/heroku-buildpack-hugo.git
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