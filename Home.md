![PunishControl Wiki](https://cdn.discordapp.com/attachments/651368918275063810/849332927916539904/40bcd7ed.png)

# Before You Purchase
### Compatibility
Java: 8-11 <br>
Spigot versions: 1.8.8, 1.12.2, 1.16.4 (Others were not tested explicitly)
### Installation
PunishControl Spigot depends on SimplixCore.
PunishControl BungeeCord depends on SimplixCore & Protocolize.
Both dependencies will be downloaded automatically but can also be downloaded manually.
> Drag & Drop PunishControl into your plugins-folder restart it and you're done.
> You don't have to install PunishControl to all your sub-servers if you have a BungeeCord network.
# Feature overview
#### Menu system [BungeeCord native]
PunishControls menus system provides an all-in-one dashboard
over everything that's happening in the game.
![Imgur](https://imgur.com/NjxQymI.png)
##### Groups
PunishControl has an inbuild group system. These groups are used to determine which actions players should be allowed to take.
Using this system you can restrict the duration of punishments, 
exempt specific players from punishments and more.
Those groups can be configured in the settings.conf:

![Imgur](https://imgur.com/1SQk23D.png)
#### Punishment templates
PunishControl has full support for punishment templates.
This way your staff does not have to learn custom reasons - you can just select them from the templates directly.
Punishment templates can help to make the punishments takes by your staff more uniform so your server can become more professional.

Punishments templates are stored in the specified database and can be created using the menu system.

/punishcontrol menu -> Management -> Punishment tempaltes

![Imgur](https://imgur.com/4ufh7cC.png)
#### Auto punishments
AutoPunishments take punishment templates one step further.
AutoPunishments are punishments whose severity increases automatically.
Example: The first time a player gets banned for the reason: "Hacking" the duration will be 30days, the second time 90 days, and so on.
This frees from deciding how a player's violation should be handled over and over again - You can just define a policy once.

/punishcontrol menu -> Management -> Auto Punishments

![Imgur](https://imgur.com/hVlSztX.png)

#### Unban / Unmute reasons
PunishControl features a way to log why a player's punishment was removed. This way you can keep track of your staff better.
You can just append a reason when you unban a player: /unban <player> <reason>

# First steps
#### Important commands
The main command is /punishcontrol. /pun is an alias.
Permission: punishcontrol.commands.main
It will give you an overview of what to do next.
![Imgur](https://imgur.com/qoCQ2Kp.png)

/punishcontrol perms list 
Will give oyu an overview of all permissions that punishcontrol has. 
![Imgur](https://imgur.com/5tsJlgn.png)
#### Change locale
![Imgur](https://imgur.com/FT5IjpZ.png)
#### Setup MySQL
![Imgur](https://imgur.com/dizhleT.png)
#### Setup punishment templates
#### Setup auto punishments
#### Create a group
# Further steps
#### Commands
#### Permissions
#### Advanced settings
#### Library system
# Q&A