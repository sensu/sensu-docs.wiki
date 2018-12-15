Current monitoring as of 12/2018:

- Pingdom uptime check with Slack, PagerDuty, and SMS alerts [playbook](https://github.com/sensu/reliability/wiki/How-to-Respond-to-a-Docs-Outage)
- Pingdom real-user monitoring
- [Heroku metrics](https://dashboard.heroku.com/apps/sensu-docs-site/metrics/web?ending=0-hours-ago&starting=168-hours-ago) with email alerts

### Objectives
- Users can access the site reasonably quickly.
- Monitoring for the docs site helps us understanding the experience our users have accessing the site.
- Automated monitoring does not negatively impact Google Analytics metrics.
- Alerts for the docs site are actionable.

### Metrics

- Collect data for an uptime metric.

### Alerts

- Send an alert if the docs site in unreachable.
- Send an alert if the docs site is load unacceptably slowly.
- Send an alert if a dependency of the docs site is unavailable.

### Pipelines

- [Sensu Slack handler](https://github.com/sensu/sensu-slack-handler)
- [Sensu PagerDuty handler](https://github.com/sensu/sensu-pagerduty-handler)
- [Sensu Plugins Go check](https://github.com/portertech/sensu-plugins-go)

---

## How the alert works

Pingdom checks whether the site is up every minute. Once the site is down for five minutes, Pingdom sends an alert to:

- Sensu docs team (email and SMS)
- #alerts in the Sensu Slack
- Email Customer Reliability oncall rotation as a low urgency alert

Pingdom sends an alert when the site is back up, but does not send additional site-down alerts for a single outage.

## How to respond to the docs site being down

1. Post to #alerts in Slack to confirm that you're responding to the alert.
2. Check to see if you can access the site: [docs.sensu.io](https://docs.sensu.io/), [Clients API Reference](https://docs.sensu.io/sensu-core/1.4/api/clients/), [Enterprise Handlers Overview](https://docs.sensu.io/sensu-enterprise/3.0/built-in-handlers/)
3. Visit the [heroku dashboard](https://dashboard.heroku.com/apps/sensu-docs-site/activity). (Log in with your personal credentials.) And check the [activity page](https://dashboard.heroku.com/apps/sensu-docs-site/activity) to see if the latest build failed.
4. Redeploy the site from [the deploy page](https://dashboard.heroku.com/apps/sensu-docs-site/deploy/github) by selecting the Deploy a GitHub Branch option. (You may need to authorize GitHub on Heroku.)
5. Verify that you can access the site.
6. Post to #alerts to confirm that you've resolved the outage.