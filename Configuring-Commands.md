# Commands.xml
[One of the XML files](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Servers) you need to edit is Commands.xml, which lists each command along with its description, whether it's enabled, whether it's only for moderators, whether it's only for use in the bot channel, and each of its parameters and their type.  
By default, all commands have **ModeratorsOnly** set to true, so go ahead and set all of them that you want to be used by regular users to false.  
  
Below is a full list of commands. Bolded commands are intended to be used by moderators only. The symbol ("?" by default), depends on what you set as the [Command Prefix in BotOptions.xml](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Bot-Options).
## Commands List
?say <message> - Make the bot repeat a message.  
?about <keyword> - Get info about a file format.  
?help - Get info about using the bot. (Shows this message, but only the commands the user is allowed to use).  
**?set game <game> - Change the Currently Playing text.**  
?grant <roleName> - Grant yourself the specified opt-in role.  
?remove <roleName> - Remove the specified role from yourself.  
?list - Lists info keywords.  
**?warn <mention> <reason> - Warn a user.**  
**?mute <mention> <reason> - Mute a user.**  
**?unmute <mention> - Unmute a muted user.**  
**?lock - Lock a channel.**  
**?unlock - Unlock a channel.**  
**?kick <mention> <reason> - Kick a user.**  
**?ban <mention> <reason> - Ban a user.**  
**?redirect <channel> - Redirect discussion to another channel.**  
**?clear warns <mention> - Clears all warns that a user received.**  
**?clear warn <index> <mention> - Clears a warn that a user received.**  
?show warns <mention> - Show all current warns.  
?show msginfo - Show info about the last deleted message.  
**?prune lurkers - Removes all users with the Lurkers role.**  
**?prune nonmembers - Removes all users without the Members role.**  
?get id <roleName> - Get the ID of a role without pinging it.  
?create color <colorValue> <roleName> - Create a role with a specific color  
?give color <roleName> - Assigns yourself a role with a specific color  
?show colors - Lists all color roles that you can assign to yourself  
?update color <colorValue> <roleName> - Change an existing role's color value.  
?rename color <roleName> - Change an existing color role's name.  
?markov <msg> - Replies with a randomly generated message.  
?reset markov - Resets the markov dictionary.  
?translate <text> - Run the message through multiple languages and back.  
**?delete <amount> - Deletes a set number of messages from the channel.**  
?pin <messageId> - Saves message to a pinned message channel. (Requires [Pins Channel ID to be set in Channels.xml](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Channels))