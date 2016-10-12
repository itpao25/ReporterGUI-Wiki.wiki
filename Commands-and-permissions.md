## Users commands

<br />
**Note: all permissions can be "Reportergui.<perm>" or "rrg.<perm>"**
<br /><br />

Command  | Permission | Description
------------- | ------------- | ---------------
report <player name>  | rrg.usage | Report player using GUI system
reportcli <player name> <motivation>  | rrg.usagecli | Report the player using CLI system [Report without the GUI system]

## Admin commands

command  | permission | description
------------- | ------------- | ---------------
reporterGUI view &#60;player name&#62;  | rrg.view | View all report for user order by id desc
reporterGUI view-id &#60;id&#62;  | rrg.view-id<br />rrg.view-id.other | View information for report
reporterGUI delete &#60;id&#62;  | rrg.delete | Delete a report
reporterGUI clear &#60; -all &#124; --all-approved &#124; --all-declined &#124; --all-expired &#124; nickname &#124; -id &#62; | rrg.clear | Delete reports
reporterGUI list [-sall / -approved / -expired / -declined / -open ] [page] | rrg.list | List reports<br /> Flag "-sall" display reports of all servers. Required permission: rrg.list.all
reporterGUI search / s [-p] [page] &#60;text&#62;  | rrg.search | Search report using text
reporterGUI history [-sall] [today / yesterday / week / month] [page] | rrg.history | History of reports
reporterGUI tp <id report> | rrg.tp | Teleport on report location
reporterGUI reload | rrg.reload | Reload configuration
reporterGUI debug [on / off] | rrg.debug | Enable or disable debug mode for find errors
### Change status of an report
command  | permission | description
------------- | ------------- | ---------------
reporterGUI approve &#60;id&#62; | rrg.status | set the status of an report as approved
reporterGUI open &#60;id&#62; | rrg.status | set the status of an report as reopened
reporterGUI decline &#60;id&#62; | rrg.status | set the status of an report as declined
reporterGUI expire &#60;id&#62; | rrg.status | set the status of an report as expired

## Notes
command  | permission | description
------------- | ------------- | ---------------
reporterGUI note add &#60;report id&#62; &#60;text&#62;  | rrg.note | Insert a new note for report using id
reporterGUI note delete &#60;report id&#62; &#60;note id&#62;  | rrg.note | Delete a note using id
reporterGUI note list &#60;report id&#62; | rrg.note | View all report for report 

## Staff permissions

permission | description
------------- | -------------
rrg.receive | Permission to receive reports
rrg.exempt | Permission for ignore reports from players
rrg.bypasscooldown | Bypass waiting time between two reports. (ideal for VIP or staff)
rrg.exemptchatfilter | Bypass blacklist word on the chat.
rrg.view | Permission for view all report through command in-game
rrg.view.join | Permission for view stats of player when join on the server
rrg.view.other | Permission for view info of all reports
rrg.status | change the status of an report
rrg.joinsilence | Permission for join in silence mode (whitout view stats of player)