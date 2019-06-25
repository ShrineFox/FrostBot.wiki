# Filters.xml
[One of the XML files](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Servers) you need to edit is Filters.xml, which lists terms that the bot should auto-delete (and optionally auto-warn the user as well).
## Enabled
Set this to true to use filtering. If you set it to false, all filters in this document will be ignored.
## Auto Warn User
Set this to true if you want the bot to give the user a warn for using this term. Keep in mind that this may be frustrating for users if they didn't know the word was filtered, so make sure everyone is on the same page.
## Adding new terms
By default, there is one example term (quagga) provided. Copy/paste the entire <Filter></Filter> tags to the next line and fill it out with another term to have multiple.
![Filter](https://i.imgur.com/gFND1H5.png)