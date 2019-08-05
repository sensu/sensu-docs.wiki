The Sensu docs are monitored using the Sensu CR Caviar project.

- https://github.com/sensu/monitoring-caviar
- https://docs.sensu.io/sensu-go/latest/getting-started/demo/

### If GitHub is having issues

You can deploy the master branch directly from heroku in browser or via command line.

### If Travis is having issues

You can test the hugo build locally using the ‘yarn` command, however this won’t run the JSON validator or any other automated tested tied to the CI process.

### If Heroku is having issues

In this case, the site is probably down. You may need to wait until Heroku's issues are resolved for the site to come back up. You can try restarting all dynos through Heroku (main sensu-docs view, More menu).

