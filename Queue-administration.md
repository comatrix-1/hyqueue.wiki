# Admin index page
`/admin`

This is the page that is required to be setup before the queue can be opened and used. Here you can
* Set the visible fields for user
* Provide feedback and privacy policy links
* Other queue configurations
* Opening hours
![admin index page](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/page-admin-index.png)

# Admin dashboard page
`/admin/dashboard`

This is the page that can be used to handle tickets on a per-ticket basis in case they end up in the wrong queue. The available queues to put tickets in are queue names with **[ALERT]**, **[PENDING]**, **[DONE]** or **[MISSED]**.

![admin dashboard page](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/page-admin-dashboard.png)

# Admin get links page
`/support`

Here you can find the main links
* Queue: users can join the queue at this URL
* QR Code: users can join the queue by scanning this QR code
* TV Queue View: this view can be projected up on a big screen to physically show people the current state of the queue

![admin get links page](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/page-admin-get-links.png)

# Admin management page
`/admin/management`

The server (person) managing a counter can mainly use this page to easily manage the queues. This includes
* Calling the next ticket in line
* Marking the current ticket as missed if the user doesn't show up
* Marking the current ticket as done

![admin management page](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/page-admin-management.png)