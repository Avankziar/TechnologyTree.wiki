To install the plugin, the following steps must be completed:
* The server is a Spigot server OR a fork of it. (E.g. Paper Spigot, etc.)
* The server has a MySQL database. Most of these are included in rented servers. This would have to be installed on a root server. If this is not the case.
* Place the plugin jar file in the plugin folder.
* Restart the server. A folder with the name 'TechnologieTree' must be created in the plugin folder.
* In the 'TechnologieTree' folder is the 'config.yml' file. There are several sections there:
* * The path **'Language''' determines the language. **'ENG'** for English, **'GER'** for German.
* * The path with **'Mysql'** must contain the information for **'Host, Port, DatabaseName, User & Password'** with your data. A detailed description is given in the **'config.yml'** of what is what.
* * After all information has been entered correctly, the path **'Mysql.Status'** must be set to **'true'**.
* **Theoretically** all other files can now also be set for the plugin. However, rudimentary numbers are given, especially for the categories and technologies. You can most likely create these all at once. So see below here for.
* Restart server. You are now finished with the “normal” installation.

# Change settings after installation
Well, this plugin is very settings-intensive. To ensure that incorrect data does not end up on the Mysql later, I recommend two options, depending on your level of knowledge.<br>

If you have an understanding of database systems and how to use them, for example phpMyAdmin, and can find your way around there well, you can trunc or delete the tables at any time if major changes are made. **ATTENTION!** I only recommend this if your plugin has **not** been live for a long time!<br>
This means that if players have already earned TTExp etc. or have unlocked technologies, I would always recommend a dev environment. (But given your level of knowledge, I think this is basic knowledge for you)

If you have no idea about database systems and how to use them, for example phpMyAdmin, I recommend that you shut down the server after you have made the basic settings. Take the plugin off and create/edit the files at your leisure. This means that no incorrect data can get into the database. In general, when testing, it is always recommended to use a server and a MySQL connection that has no impact on your live operation. Basically where you can try things out.