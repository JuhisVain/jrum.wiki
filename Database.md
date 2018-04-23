# The database model

The relational database holds two tables: "fuser" for users and "fdiscussion" for stored discussions.
### fuser
The table of users holds the basic data for a user.
* UserID - automatic value used in linking user's posts to his nickname.
* Nickname - username the user typed when signing up.
* Password - password the user typed when signing up, hashed with php's 'password_hash( * ,PASSWORD_DEFAULT)'.
* Signature - a text the user may type in his settings page, shown at the bottom of his posts.
* Moderator - a boolean used for determining his rights to destroy topics. Defaults to 0.
There is no user interface to flip the moderator bit. It has to be manually set in the database.

### fdiscussion
* DiscussionID - automatic id number of discussion topic. Used for ordering the discussions on index page and for linking to the discussion's xml-file.
* UserID - refers to the discussion's starter user.

### The xml files
The xml-files are written as /topics/[DiscussionID].xml. Meaning that the topics are found using DiscussionIDs from the fdiscussion table.
* nameOfTopic - The text a user typed when creating the topic.
* post - user made posts are stored in these.
* postTimeDate - holds time data of when the post was made. The first post's postTimeDate is also used for the whole topic's creation time.
* postContent - text a user has typed when creating the post.

![Picture of database](https://github.com/JuhisVain/jrum/blob/master/other/DBmodel.jpg)

#### note: Due to having to deploy this thing on azure, there is some strange code in "post_creator.php" in the function "createNewPost($content,$discussion)". You will most likely want to uncomment the "sensible server" part and remove the ' while (!fwrite(blabla)) ' stuff.