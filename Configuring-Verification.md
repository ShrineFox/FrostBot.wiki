# Verification.xml
[One of the XML files](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Servers) you need to edit is Verification.xml, used for setting up a channel that new users must read and reply to successfully in order to gain the Member Role. By restricting the permissions of users without this role, you can prevent them from reading or typing in other areas of the server until they are verified.  
![Verified](https://i.imgur.com/GGOXSMG.gif)
## Enabled
If this is set to **true**, all messages that do not match the _Verification Message_ are automatically deleted in the _Verification Channel_. If it's set to **false**, the bot will no longer delete messages in this channel or grant roles upon successful verification.
## Verification Channel
This is the channel where new users must type their message in order to gain the _Member Role_.
## Verification Message
The _MessageText_ must contain a letter, word or phrase the user has to type (like a password) in order to gain the _Member Role_. It is not case sensitive. It might be a good idea to make it something like "I have read and agreed to the rules" and, if you have a channel for rules, instruct them from there to type that in the _Verification Channel_.
![Verified2](https://i.imgur.com/XCqk3VH.png)