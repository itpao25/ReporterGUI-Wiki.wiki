## Users commands

Command  | Permission | Description
------------- | ------------- | ---------------
report <player name>  | ReporterGUI.usage | Report player using GUI system
reportcli <player name> <motivation>  | ReporterGUI.usagecli | Report the player using CLI system [Report without the GUI system]

## Admin commands

command  | permission | description
------------- | ------------- | ---------------
reporterGUI view &#60;player name&#62;  | ReporterGUI.view | View all report for user order by id desc
reporterGUI view-id &#60;id&#62;  | ReporterGUI.view | View information for report
reporterGUI delete &#60;id&#62;  | ReporterGUI.delete | Delete a report
reporterGUI clear &#60;name player&#62; | ReporterGUI.clear | Delete all report for player (using username)
reporterGUI list [-sall] [page] | ReporterGUI.list | List reports<br /> Flag "-sall" display reports of all servers. Required permission: ReporterGUI.list.all
reporterGUI search / s [-p] [page] &#60;text&#62;  | ReporterGUI.search | Search report using text
reporterGUI history [today / yesterday / week / month] [page] | ReporterGUI.history | History of reports
reporterGUI reload | ReporterGUI.reload | Reload configuration
reporterGUI debug [on / off] | ReporterGUI.debug | Enable or disable debug mode for find errors
### Change status of an report
command  | permission | description
------------- | ------------- | ---------------
reporterGUI approve &#60;id&#62; | ReporterGUI.status | set the status of an report as approved
reporterGUI open &#60;id&#62; | ReporterGUI.status | set the status of an report as reopened
reporterGUI decline &#60;id&#62; | ReporterGUI.status | set the status of an report as declined
reporterGUI expire &#60;id&#62; | ReporterGUI.status | set the status of an report as expired

## Notes
command  | permission | description
------------- | ------------- | ---------------
reporterGUI note add &#60;report id&#62; &#60;text&#62;  | ReporterGUI.note | Insert a new note for report using id
reporterGUI note delete &#60;report id&#62; &#60;note id&#62;  | ReporterGUI.note | Delete a note using id
reporterGUI note list &#60;report id&#62; | ReporterGUI.note | View all report for report 

## Staff permissions

permission | description
------------- | -------------
ReporterGUI.receive | Permission to receive reports
ReporterGUI.exempt | Permission for ignore reports from players
ReporterGUI.bypasscooldown | Bypass waiting time between two reports. (ideal for VIP or staff)
ReporterGUI.exemptchatfilter | Bypass blacklist word on the chat.
ReporterGUI.view | Permission for view all report through command in-game
ReporterGUI.view.join | Permission for view stats of player when join on the server
ReporterGUI.status | change the status of an report
ReporterGUI.joinsilence | Permission for join in silence mode (whitout view stats of player)