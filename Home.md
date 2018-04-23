### This is a simple discussion forum implemented with php.

### Notes
* The topics are ordered by their automatically incremented IDs. So if nobody goes messing around in the database the topics will be ordered by their creation time, not by latest post in topic.
* The times shown seem to be determined by server location.
* When creating a new topic at the index page you get sent back to the index page and an empty topic is created. You will then need to go to the topic and write your starting post. The empty topics are not hidden so anyone can potentially get in there and write the first post.

### Todo (not that I'm doing them)
* Hide empty topics from other users. Or rather create a new page from where you can write the topic name and first post at the same time.
* Topic start times to fdiscussion-table in database
* Make writing files safer on unreliable servers
* More moderation options for mods (banning users etc.)