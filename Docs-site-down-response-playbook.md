When you receive a PagerDuty notification that the Sensu docs site is down, first visit [docs.sensu.io](docs.sensu.io) to confirm the site is not working.

If the site is in fact down, redeploy the site with Heroku:
1. Log in to the [Sensu docs site app](https://dashboard.heroku.com/apps/sensu-docs-site).
2. Click the **Deploy** tab.
3. Scroll down to "Manual Deploy" and click **Deploy Branch**.
4. Wait for the docs site to build.
5. Visit [docs.sensu.io](docs.sensu.io) to confirm that the manual deployment fixed the problem.

If the manual deployment did not fix the problem:
1. Click the **Resources** tab.
2. Scroll down to the "Add-ons" list and click **Papertrail**.
3. In the Papertrail log window, search for the word "error."
4. Read through the search results and find the error that matches the date and time of the docs site failure.
5. Find the error code in the [list of Heroku error codes](https://devcenter.heroku.com/articles/error-codes).
6. Copy and paste the Papertrail log entry for the error and a link to the relevant error code information in the #reliability channel in Slack.

We are tracking all incidents that cause the docs site to go down in the [Docs site down spreadsheet](https://docs.google.com/spreadsheets/d/101OTb26IoK0h-3GBPAEr0urecouv8o5nupmfluhOheA/edit#gid=0).