### The following pages are ones you can navigate to:
* index.php 
--The starting page. This is what you should navigate to.
* disc.php 
--Linked to by topics on the index page as for exemple: disc.php?discussion=1. Without GET you won't get anything.
* usersettings.php 
--Currently only has a signature input field.

The pages all use the same panel and footer functions from site_setup.php.

**site_setup** has functions for panel and footer. It also handles POST requests for topic and post creation and topic destruction as well as directs logins and signups to login_handler.php.

**login_handler** holds functions for signing and logging in and out, as well as checking for loggedin and moderator rights status and translating userIDs to nicknames.

**post_creator** handles writing and destroying topics and posts to xml.

**db_handling** is used to create a connection to the database.
