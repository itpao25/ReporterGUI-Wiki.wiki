<br />
**Note: all permissions can be "Reportergui.<perm>" or "rrg.<perm>"**
<br /><br />


# Permissions
It's enough use this permissions for use this plugin to the best

Permission | Description
------------- | -------------
rrg.users | All users permissions
rrg.admins | All admins permissions

<br /><br /><br /><br />
## Users commands
Command  | Permission | Description
------------- | ------------- | ---------------
report <player name>  | rrg.usage | Report player using GUI system
reportcli <player name> <motivation>  | rrg.usagecli | Report the player using CLI system [Report without the GUI system]

## Admin commands

command  | permission | description
------------- | ------------- | ---------------
rrg view [-r] &#60;player name&#62; [page]  | rrg.view | View all report sended by user<br />Use "**-r**" for view all report on the user
rrg view-id &#60;id&#62;  | rrg.view-id<br />rrg.view-id.other | View information for report
rrg delete &#60;id&#62;  | rrg.delete | Delete a report
rrg clear &#60; -all &#124; --all-solved &#124; --all-declined &#124; --all-expired &#124; nickname &#124; -id &#62; | rrg.clear | Delete reports
rrg list [-sall] [ -solved / -expired / -declined / -open ] [page] | rrg.list<br />rrg.list.other | List reports<br /> Flag "-sall" display reports of all servers. Required permission: rrg.list.all
rrg search / s [-p] [page] &#60;text&#62;  | rrg.search | Search report using text
rrg history [-sall] [today / yesterday / week / month] [page] | rrg.history | History of reports
rrg tp <id report> | rrg.tp | Teleport on report location
rrg reload| rrg.reload | Reload configuration
rrg debug <on | off> | rrg.debug | Enable or disable debug mode for find errors
rrg notify <on / off> | rrg.notiufy | Enable or disable chat notifications
### Change status of an report
command  | permission | description
------------- | ------------- | ---------------
rrg solve &#60;id&#62; | rrg.status | set the status of an report as solved
rrg open &#60;id&#62; | rrg.status | set the status of an report as reopened
rrg decline &#60;id&#62; | rrg.status | set the status of an report as declined
rrg expire &#60;id&#62; | rrg.status | set the status of an report as expired

## Notes
command  | permission | description
------------- | ------------- | ---------------
rrg note add &#60;report id&#62; &#60;text&#62;  | rrg.note<br />rrg.note.other | Insert a new note for report using id
rrg note delete &#60;report id&#62; &#60;note id&#62;  | note.other.delete | Delete a note using id
rrg note list &#60;report id&#62; | rrg.note | View all report for report 

## Staff permissions

permission | description
------------- | -------------
rrg.receive | Permission to receive reports
rrg.exempt | Permission for ignore reports from players
rrg.bypasscooldown | Bypass waiting time between two reports. (ideal for VIP or staff)
rrg.exemptchatfilter | Bypass blacklist word on the chat.
rrg.view-join.own | Permission for view own stats of the player
rrg.view-join.other | Permission for view other stats - when a player joins
rrg.status | change the status of an report