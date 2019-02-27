# Configuration
The configuration on this plugin is very simple

There is an option called `default` which sets the players default language on join.
You may use SQL as well if you are using bungeecord.
It should look like this:
```
default: english
SQL: false
MySQL:
  hostname: localhost
  port: 3306
  database: Languages
  username: name
  password: password
```
You may change **english** to whatever language you want it to be.

NOTE:
This plugin does not have preset languages so you can make them any word you want as long as they match up in the messages.yml