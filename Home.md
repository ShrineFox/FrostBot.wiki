# Welcome to the FrostBot Wiki!
![](https://i.imgur.com/MoszbNz.png)  
This is where up-to-date information on configuring the latest release will be provided.  
To get started, read about [Creating and Inviting your new bot](https://github.com/ShrineFox/FrostBot/wiki/Creating-and-Inviting-Your-New-Bot).

# What is FrostBot?
This is a Discord bot I made using the unofficial Discord.NET library for C#.  
It's meant to enhance the experience of participating in and moderating a community server.

# What Does FrostBot Need?
- A computer running a modern version of Windows
- A bot account added to a server with admin privileges
- A user that can put said token in a .json file

# What Can FrostBot Do?
- Log incoming messages, errors, and actions to a local .txt document
- Save settings to a local .json document
- Reconnect automatically after connection is lost
- Update its own list of servers and slash commands when coming online

# What Abilities Does FrostBot Provide to Server Members?
- Change your username color easily
- Easily join and leave optional roles
- Report posts to moderators with additional info
- Pin copies of important posts to a separate channel to bypass pin limit
- Respond with randomly created sentences derived from chat history

# How Does FrostBot Benefit Moderators?
- Ability to repeat messages as bot and/or embed them in cool boxes
- Warning system for tracking rule infractions and determining fair consequences
- Slash commands to manage opt-in roles, warnings, channel IDs
- Feature to delete up to 200 consecutive messages from a channel at once
- Keep an audit log of which moderators changed what settings, deleted what posts etc.

# Why Use This Moderation System?
Discord servers can be challenging and time consuming to maintain. With that in mind, this bot frees up a lot of repetitive tasks that can be automatically handled. For instance, changing a username color, requesting access to certain channels, or pinning information.  
The biggest advantage, in my opinion, is the warn management feature. Normally, you'd have to remember each infraction a user commits and keep the receipts in case it comes time to mute, kick, or ban. Otherwise, rules may end up enforced unevenly due to miscommunication between mods, confusing standards or being AFK in general.  
This works by encouraging all your moderators to use the ``/warn`` command and relying on a simple "three strikes and you're out" approach (or however many, it's up to you). Each "warn" is a clear and inarguable data point that users can verify themselves with the ``/check warns`` command. Moderators don't have to agree on how every case should be handled, as they have already agreed to let the bot do it for them. In the event a manual override is required, moderators can use ``/clear warn`` to remove a specific warn from a user (or the warns list in general).

# Future Plans
In coming updates, here's what you might see. 
- Slash commands might have filters to only show relevant roles and channels. 
- Integers may have max/min caps. 
- The bot may be able to translate messages, send/receive DMs and handle commands "globally" (aka in DMs too).  

As for the moderation system, an effort may be made to add an optional user arbitration system. Meaning, users can trigger warns without moderator intervention if enough users report a post. This feature would still require fostering a community that wouldn't abuse said feature, so it would only aid certain servers in becoming more autonomous.