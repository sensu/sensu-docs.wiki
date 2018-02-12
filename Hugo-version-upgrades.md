## Project requirements
This project requires Hugo version 0.34 or later.

## Upgrading Hugo

We expect that there may be desirable new features, breaking changes to Hugo's API and other changes that necessitate changing the minimum version of Hugo required by this project. That said, we also want to ensure we're using a known-good version of Hugo for building our site.

As such, we've vendored the Linux 64bit executable in this project repository under the `bin` directory. This vendored executable is used by Travis CI to test our builds, so it should be updated any time we want to use new Hugo features.

When changing the version of Hugo we also need to change the `HUGO_VERSION` configuration variable in the sensu-docs-site Heroku app. This setting is used by our [Hugo buildpack](https://github.com/sensu/sensu-docs-site/wiki/Heroku-Configuration-and-Publishing#buildpack). Assuming you have [installed and configured the heroku CLI](https://github.com/sensu/sensu-docs-site/wiki/Heroku-Configuration-and-Publishing#install-the-heroku-cli), You can do this via the command line like so:

```
heroku config:set HUGO_VERSION=0.34 -a sensu-docs-site
```

### Upgrading Hugo Checklist

Please follow these steps when upgrading the version of Hugo used to test and deploy the site:

- [ ] Submit a Pull Request which upgrades the `./bin/hugo` executable
- [ ] Coordinate merging the pull request with updating `HUGO_VERSION` setting in Heroku
- [ ] Update the minimum version as documented on this wiki page
