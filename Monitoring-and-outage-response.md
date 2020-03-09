The Sensu docs are monitored using the Sensu CR Caviar project.

- https://github.com/sensu/monitoring-caviar
- https://docs.sensu.io/sensu-go/latest/getting-started/demo/

## How to respond to the docs site being down

1. Post to #alerts in Slack to confirm that you're responding to the alert.
2. Check to see if you can access the site: [docs.sensu.io](https://docs.sensu.io/), https://docs.sensu.io/sensu-go/latest/api/overview, https://docs.sensu.io/sensu-go/5.11/getting-started/enterprise
3. Visit the [heroku dashboard](https://dashboard.heroku.com/apps/sensu-docs-site/activity). (Log in with your personal credentials.) And check the [activity page](https://dashboard.heroku.com/apps/sensu-docs-site/activity) to see if the latest build failed.
4. Redeploy the site from [the deploy page](https://dashboard.heroku.com/apps/sensu-docs-site/deploy/github) by selecting the Deploy a GitHub Branch option, or using the Heroku CLI. (You may need to authorize GitHub on Heroku.)
5. Verify that you can access the site.
6. Post to #alerts to confirm that you've resolved the outage.

### If GitHub is having issues

You can deploy the master branch directly from Heroku in your browser or via command line.

### If Travis is having issues

You can test the Hugo build locally using the ‘yarn` command, however this won’t run the JSON validator or any other automated tested tied to the CI process.

### If Heroku is having issues

In this case, the site is probably down. You may need to wait until Heroku's issues are resolved for the site to come back up. You can try restarting all dynos through Heroku (main sensu-docs view, More menu).

