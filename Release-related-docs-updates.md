For each release, the Customer Reliability rep is responsible for updating the release-related information in [docs.sensu.io](https://docs.sensu.io/) site pages.

1. In a Terminal (bash or zsh) window, clone the website:
```
git clone https://github.com/sensu/sensu-docs.git && cd sensu-docs
```

2. Run the `scripts/update-sensu-version.sh` script to update the version and build numbers in the appropriate docs version:

```
$ ./scripts/update-sensu-version.sh OLD_VERSION_NUMBER OLD_BUILD_NUMBER NEW_VERSION_NUMBER NEW_BUILD_NUMBER DOCS_VERSION
```

For example:

```
$ ./scripts/update-sensu-version.sh 5.18.0 9470 5.19.0 9999 5.18
Updating Sensu version from 5.18.0 (build 9470) to 5.19.0 (build 9999) for docs version 5.18
```

This script makes the following updates:

- /sensu-go/{version}/installation/install-sensu.md (build numbers)
- /sensu-go/{version}/installation/verify.md (version numbers in AWS links)

**NOTE**: If you run the script but `git status` doesn't list any changes to the **build number** on your branch, it may be because the new doc set was created from an earlier release (not the most recent release) and uses that release's build number. Check the Windows links under https://docs.sensu.io/sensu-go/latest/installation/install-sensu/#agent-download for the old build number to use in the script.