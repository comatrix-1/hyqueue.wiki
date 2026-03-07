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

# 3. Add queue system metadata to board description
On the page of your board, find the **About This Board** button and add the following JSON as your description. You'll be able to configure these from the `/admin` page later on.

```
{
  "name": "Queue Name",
  "registrationFields": ["name"],
  "categories": [],
  "feedbackLink": "http://test.com",
  "privacyPolicyLink": "http://test.com",
  "waitTimePerTicket": 3,
  "openingHours": [
    { "day": "Monday", "startHour": "00:00", "endHour": "23:00" },
    { "day": "Tuesday", "startHour": "00:00", "endHour": "23:00" },
    { "day": "Wednesday", "startHour": "00:00", "endHour": "23:00" },
    { "day": "Thursday", "startHour": "00:00", "endHour": "23:00" },
    { "day": "Friday", "startHour": "00:00", "endHour": "23:00" },
    { "day": "Saturday", "startHour": "00:00", "endHour": "23:00" },
    { "day": "Sunday", "startHour": "00:00", "endHour": "23:00" }
  ],
  "ticketPrefix": "test",
  "isQueueClosed": true,
  "openingHoursTimeZone": "Asia/Singapore"
}
```

**Pro Tips:** 

Choose a board name that is short and easy to read. The length of the name should ideally be less than 30 characters long.

# 3. Get the API key, API token and Board ID
a. To retrieve the API Key and API Token, please refer to and complete the walkthrough found in the section titled "**Authentication and Authorization**" at https://developer.atlassian.com/cloud/trello/guides/rest-api/api-introduction.

## Trello API key
![Trello API key](https://github.com/comatrix-1/hyqueue/blob/master/wiki/assets/trello-api-key.png)

## Trello token
![Trello token](https://github.com/comatrix-1/hyqueue/blob/master/wiki/assets/trello-token.png)

b. To retrieve the Board ID, you can look at the URL of your board, which would look similar to https://trello.com/b/zlksMWQT/mps.

# Summary
At this stage, you should

* Have created a template Trello board that you will be using as the admin panel for your queue
* Know your API Key, API Token and Board ID

You are now ready for the next step: [Deploy To Netlify](https://github.com/comatrix-1/hyqueue/wiki/Deploy-to-Netlify)