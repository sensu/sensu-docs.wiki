When you receive a PagerDuty notification that the Sensu docs site is down, follow these steps:

1. Visit docs.sensu.io to confirm that the docs site is down.
2. Redeploy the site with Heroku:

   a. Log in to the [Sensu docs site app](https://dashboard.heroku.com/apps/sensu-docs-site).
   b. Click the *Deploy* tab.
   c. Scroll down to "Manual Deploy" and click *Deploy Branch*.
   d. Wait for the docs site to build.
   e. Visit docs.sensu.io to confirm that the manual deployment fixed the problem.

If the manual deployment does not fix the problem:
1. Click the *Resources* tab.
2. Scroll down to the "Add-ons" list and click *Papertrail*.
3. In the Papertrail log window, search for the word "error."
4. Read through the search results and find the error that matches the date and time of the docs site failure.
5. Find the error code in the [list of Heroku error codes](https://devcenter.heroku.com/articles/error-codes).
6. Copy and paste the Papertrail log entry for the error and a link to the relevant error code information in the #reliability channel in Slack.