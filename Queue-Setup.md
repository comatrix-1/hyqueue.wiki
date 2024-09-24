# Requirements
1. Trello board ID
2. Link to feedback page (optional)
3. Link to privacy policy page (optional)

# Queue admin
Log in to the admin panel at /admin/login e.g. htp://example.com/admin/login, and the page should prompt you to login. Using the Trello board ID, let the application connect to your Trello board. Once authenticated, head to /admin if not already there, and continue with queue setup.

![Admin index page](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/page-admin-index.png)

## Sections
* Registration Fields: Check the checkbox to make the field appear (as a required field) when users try to join the queue. Categories can be used to split your queue into subqueues e.g. by priority, and if none are set, the dropdown will not appear for users.
* Feedback link, privacy link: set these here.
* Ticket prefix: appends a prefix to the start of the Trello cards, doesn't affect functionality. This could possibly be used for tagging during different periods.
* Wait time per ticket: shows the estimate to the user in queue for estimated waiting time.
* Opening hours: Take note of time zone. The queue is closed by default if no opening hours are set. 

Now your queue is ready!  [Configuring Your New Queue](https://github.com/comatrix-1/hyqueue/wiki/Configuring-Your-New-Queue)