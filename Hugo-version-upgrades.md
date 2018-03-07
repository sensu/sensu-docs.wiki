## Project requirements
This project requires Hugo version 0.34 or later.

## Upgrading Hugo

We expect that there may be desirable new features, breaking changes to Hugo's API and other changes that necessitate changing the minimum version of Hugo required by this project. That said, we also want to ensure we're using a known-good version of Hugo for building our site.

Our `Gruntfile.js` implements tasks which automatically install Hugo as needed. The version to be installed is determined by the value of `HUGO_VERSION` environment variable, which grunt will default to 0.34.0 if not otherwise set.