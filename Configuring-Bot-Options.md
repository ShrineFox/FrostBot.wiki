# BotOptions.xml
[One of the XML files](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Servers) you need to edit is BotOptions.xml, which has an important assortment of general settings for your server.
## Command Prefix
The Command Prefix is the symbol that goes before every command the bot uses. By default, it's "?" so usage would look something like "?say message". You can change it to any single character, such as "!" or "~". It's up to you.
## Warn Levels
When users receive warnings, the bot checks to see if their overall number of warnings meets one of these thresholds. By default, users get muted after two 2, kicked after 3, and banned after 4. You can set these higher, or even insanely high (like 99) if you only want to issue penalties manually.
## Message Limits
**Maximum Duplicates** determines how many identical messages a user can send in a row before the duplicates start getting deleted and they earn a warn. By default it's 3 (to allow accidental double-posts), but once again you can set it really high to prevent this.  
**Minimum Length** is the number of characters a message must have. By default it's zero, but you can set it to 1 to prevent single-character messages.
**Minimum Alphanumeric Characters** is how many numbers/letters a message is required to have. This one is also zero by default, but setting it any higher will eliminate messages that only contain symbols or punctuation.
## Strings
**Lock/Unlock/Mute/Unmute Message** are optional messages that go at the end of the embed the bot posts, notifying the channel of this change. You can make it as harsh, funny or as friendly as you want, or even leave it empty.  
**No Permissions Message** is what's shown when a regular user tries to use a Moderator-only command.  
**Bot Icon URL** is the url of an image that the bot will use as a thumbnail when embedding things like the command list/info list.  
**WelcomeMessage** is the text that the bot will ping a user with on join (if enabled).  
All of the above (except the icon url) can use Discord markup.
## Markov
These settings relate to the Markov command, which jumbles old server messages into new sentences for fun.  
**AutoMarkov** (off by default) allows the bot to reply to incoming messages with a new markov message.  
**Bot Channel Only** (off by default) restricts auto-markov to the bot channel.  
**AutoMarkov Frequency** is a percentage out of 100 of how often the bot should reply with a markov message.  
**Minimum Length** is the number of characters a markov message should ideally have. Keep in mind that if it can't generate a message of this length, it will fall back to the default.