## Users commands

Command  | Permission | Description
------------- | ------------- | ---------------
report <player name>  | ReporterGUI.usage | Report player using GUI system
reportcli <player name> <motivation>  | ReporterGUI.usagecli | Report the player using CLI system [Report without the GUI system]

## Admin commands

Command  | Permission | Description
------------- | ------------- | ---------------
reporterGUI view &#60;player name&#62;  | ReporterGUI.view | View all report for user order by id desc
reporterGUI view-id &#60;id&#62;  | ReporterGUI.view | View information for report
reporterGUI delete &#60;id&#62;  | ReporterGUI.delete | Delete a report
reporterGUI clear &#60;name player&#62; | ReporterGUI.clear | Delete all report for player (using username)
reporterGUI complete &#60;id&#62; <br /> reporterGUI waiting &#60;id&#62;| ReporterGUI.status | Delete all report for player
reporterGUI list | ReporterGUI.list | List of the last 20 reports
reporterGUI reload | ReporterGUI.reload | Reload configuration
reporterGUI debug [on / off] | ReporterGUI.debug | Enable or disable debug mode for find errors

## Staff permissions

Permission | Description
------------- | -------------
ReporterGUI.receive | Permission to receive reports
ReporterGUI.exempt | Permission for ignore reports from players
ReporterGUI.bypasscooldown | Bypass waiting time between two reports. (ideal for VIP or staff)
ReporterGUI.exemptchatfilter | Bypass blacklist word on the chat.