If you have not created a Trello account, please do so at https://trello.com/ before proceeding.

# 1. Create a new board for your queue system.
a. Click the "+" icon under "Your boards" in the left panel.
b. Type a board name and click "Create".

# 2. Create at least 4 lists

* 1 list where name contains [PENDING] - this will be the queue for anyone who joins.
* 1 list where name contains [DONE] - this will be the queue for all those who have been served.
* 1 list where name contains [MISSED] - this will be the missed queue, for those who were not around when their queue number was called.
* 1+ lists where name contains [ALERT] - these will contain the tickets currently at each server/ counter/ booth.

**Note: these in brackets [] are crucial to the system!**

![](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/trello-board.png)

**Pro Tips:**

Choosing a board name that is short and easy to read.
The length of the name should ideally be less than 30 characters long.

# 3. Get the API key, API token and Board ID
a. To retrieve the API Key and API Token, please refer to and complete the walkthrough found in the section titled "**Authentication and Authorization**" at https://developer.atlassian.com/cloud/trello/guides/rest-api/api-introduction.

b. To retrieve the Board ID, you can look at the URL of your board, which would look similar to https://trello.com/b/zlksMWQT/mps. Note that the board ID in this instance is "**zlksMWQT**"

c. To allow Trello to accept API requests, add the URL of the application e.g. [https://example.com](https://example.com/) into API key -> Allowed Origins at https://trello.com/power-ups/admin.

# Summary
At this stage, you should

Have created a template Trello board that you will be using as the admin panel for your queue
Know your API Key, API Token and Board ID
You are now ready for the next step: [Deploy To Netlify](https://github.com/comatrix-1/hyqueue/wiki/Deploy-to-Netlify)