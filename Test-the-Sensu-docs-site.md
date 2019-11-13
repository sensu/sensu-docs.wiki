To test changes to the sensu-docs site before publishing, use Heroku to deploy it to https://docs-staging.sensu.io.

1. Create a pull request for the site updates you want to test in the [sensu-docs repo](https://github.com/sensu/sensu-docs).
2. Log in to the [Sensu Heroku apps](https://dashboard.heroku.com/teams/sensu/apps).
3. Click **sensu-docs**.
4. Click **sensu-docs-stage**.
5. Select the **Deploy** tab.
6. Scroll down to the **Manual deploy** section. In the drop-down menu, select the sensu-docs repo branch that includes the pull request you want to test.
7. Click **Deploy Branch**.

Wait for Heroku to run the deploy process. When it is finished, you will see the message "Your app was successfully deployed." with a **View** button. Click the **View** button or open https://docs-staging.sensu.io to view and test your changes on the staging site.


