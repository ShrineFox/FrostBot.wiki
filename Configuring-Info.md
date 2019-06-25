# Info.xml
[One of the XML files](https://github.com/Amicitia/JackFrost-Bot/wiki/Configuring-Servers) you need to edit is Info.xml, which keeps track of embeddable descriptions/links users can look up using the `?about <keyword>` command. A list of keywords can also be shown using `?list`.
![Lists](https://i.imgur.com/1VtBD4Z.gif)
## Keywords
These should be separated by a comma and a space, like: `example, example2`. Both `?about example` and `?about example2` would show users the same embedded description and set of links.
## About
This is a text string that can use Discord formatting. It should provide a detailed description on the keyword the user is looking up.
## Links
This is a list of helpful hyperlinks to places on the web the user can look for more information related to the keyword. This uses Discord formatting as well, which for links is similar to Github and Reddit:  
``[Link Name](Link URL)``
![XML](https://i.imgur.com/PUzUV3I.png)