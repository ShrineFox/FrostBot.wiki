# Channels.xml
[One of the XML files](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Servers) you need to edit is Channels.xml, which keeps the IDs and a few miscellaneous settings for specific types of channels.
## Welcome
Use Discord's Developer Mode to get the ID of the channel in your server that you want new members to be pinged on join with the Welcome Message. 
Set **EnableWelcomeMessageOnJoin** to false to disable the Welcome Message.
## Bot Logs
If you want, you can turn a channel into an audit log of what moderator uses what command, and in what channel. This is useful because the normal audit log does not keep track of this. Set **EnableBotLogs** to false if you don't want to use this feature.  
![Log](https://i.imgur.com/oIvIdw1.png)
## Bot Channel
Set the ID of a channel where it's okay for people to go crazy with bot commands. Duplicate checking will be disabled for this channel, and you can make it so that particularly long/spammy commands (like ?help/?list or ?translate/?markov) only work in this channel. 
## Media-Only Channel
This is a channel where anything that doesn't include an image/video link or attachment gets auto-deleted.
## Pins
The pins channel is where "pinned" messages using the bot get embedded.