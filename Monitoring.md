Current monitoring as of 12/2018:

- Pingdom uptime check with Slack, PagerDuty, and SMS alerts [playbook](https://github.com/sensu/reliability/wiki/How-to-Respond-to-a-Docs-Outage)
- [Heroku metrics](https://dashboard.heroku.com/apps/sensu-docs-site/metrics/web?ending=0-hours-ago&starting=168-hours-ago) with email alerts
- Pingdom real-user monitoring

### Objectives
- Users can access the site reasonably quickly.
- Monitoring for the docs site helps us understanding the experience our users have accessing the site.
- Automated monitoring does not negatively impact Google Analytics metrics.
- Alerts for the docs site are actionable.

### Metrics

### Alerts

### To do

- [ ] Define thresholds for alerting based on slow load times