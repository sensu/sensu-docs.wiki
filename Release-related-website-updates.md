For each release, the Customer Reliability rep is responsible for updating the release-related information in the sensu.io and docs.sensu.io site pages.

## Updates for sensu.io (website)

1. In a Terminal (bash or zsh) window, clone the website:
```
git clone git@github.com:sensu/website.git && cd website
```

2. Run the `scripts/update-sensu-version.sh` script to update the version and build numbers:

```
$ ./scripts/update-sensu-version.sh OLD_VERSION_NUMBER OLD_BUILD_NUMBER "OLD_MONTH DATE, YEAR" NEW_VERSION_NUMBER NEW_BUILD_NUMBER "NEW_MONTH DATE, YEAR"
```

For example:

```
$ ./scripts/update-sensu-version.sh 5.18.0 9470 "February 25, 2020" 5.19.0 9999 "March 18, 2020"
Updating Sensu version from 5.18.0 (build 9470) February 25, 2020 to 5.19.0 (build 9999) March 18, 2020
```

This script makes the following updates:

- /sensu/website/blob/master/data/site.yaml (version and build number)
- /sensu/website/blob/master/data/pages/downloads.yaml (version and build numbers, including in package links, and release date)
- /sensu/website/blob/master/data/pages/index.yaml (version number)
- /sensu/website/blob/master/data/pages/get-started.yaml (version number)

The script automatically makes and saves the updates in your local copy of the website.

## Updates for docs.sensu.io (docs site)

1. In a Terminal (bash or zsh) window, clone the website:
```
git clone git@github.com:sensu/website.git && cd sensu-docs
```

2. Open `scripts/update-sensu-version.sh`. In lines 28, 29, 32, and 33, replace `X.XX` with the correct docs version number. For example, update:
```
content/sensu-go/X.XX/installation/install-sensu.md content/sensu-go/X.XX/installation/verify.md
```

to:
```
content/sensu-go/5.18/installation/install-sensu.md content/sensu-go/5.18/installation/verify.md
```

3. Run the `scripts/update-sensu-version.sh` script to update the version and build numbers:

```
$ ./scripts/update-sensu-version.sh OLD_VERSION_NUMBER OLD_BUILD_NUMBER NEW_VERSION_NUMBER NEW_BUILD_NUMBER
```

For example:

```
$ ./scripts/update-sensu-version.sh 5.18.0 9470 5.19.0 9999
Updating Sensu version from 5.18.0 (build 9470) to 5.19.0 (build 9999)
```

This script makes the following updates:

- /sensu-go/{version}/installation/install-sensu.md (build numbers)
- /sensu-go/{version}/installation/verify.md (version numbers in AWS links)