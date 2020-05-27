### How to create sensu-docs PRs

- DO (if changing content that affects multiple versions identically) commit your changes to a single version and get approval before copying to all versions.
- DO prepend [WIP] to the PR title to indicate that the PR isn’t ready for review, and remove [WIP] when the PR is ready for review.
- DO run your changes locally to make sure things are formatted correctly.
- DO run spell check before requesting a review.
- DO send a message in #reliability when the PR is ready for review. Feel free to ask for additional approvals as you make changes and copy to other versions.
- DO merge your PR once you have approval.
- For some types of PRs, it's OK to merge without a review. For example: small typo fixes, difficult to review PRs like those fixing a lot of broken links.

### How to review PRs

- DO look for messages in #reliability and respond with an emoji if you’re volunteering to review.
- DO mark yourself as a reviewer in GitHub when reviewing or planning to review.
- DO run the site locally.
- DO test any commands or code samples.
- DO use the suggestions feature to request typo fixes and simple content changes.
- DON’T (for community contributors) ask them to duplicate to all versions. If they haven’t done it, either push to their branch or open a separate PR.
- DO (for community contributors) merge the PR.
- DO (if you request changes) go back and approve once the changes are made so that the PR can be merged.
- DO use your admin privileges to override a request-changes review to merge the PR if you've resolved the issues.

### Communication channels

#reliability in Sensu slack
- Manual posts from PR authors requesting reviews with emoji acceptances. This provides a way for the reliability team to volunteer for PR reviews without disruptive notifications.
- GitHub integration with sensu-docs. This provides a summary of recent activity in the docs repo and increase visibility for our docs efforts.

GitHub project: [sensu-docs](https://github.com/orgs/sensu/projects/7)
- In Monday planning meeting, review open PRs and make sure there’s an assigned reviewer (or two) and PRs are moving forward. This catches all PRs that have fallen through the cracks of Slack.
- New PRs appear in the "In Progress" column.

#documentation in community slack
- [Monthly docs digest updates](https://docs.google.com/document/d/1fo64bjucBsLmgDIhA7yn5sBJdYO3QH2Cizz1FIm61Kg/edit)