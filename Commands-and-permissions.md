## Users commands

Command  | Permission
------------- | -------------
report <player name>  | ReporterGUI.usage
reportcli <player name> <motivation>  | ReporterGUI.usagecli

## Admin commands

Command  | Permission
------------- | -------------
reporterGUI view &#60;player name&#62;  | ReporterGUI.view
reporterGUI view-id &#60;id&#62;  | ReporterGUI.view
reporterGUI delete &#60;id&#62;  | ReporterGUI.delete
reporterGUI clear &#60;name player&#62; | ReporterGUI.clear
reporterGUI complete &#60;id&#62; <br /> reporterGUI waiting &#60;id&#62;| ReporterGUI.status
reporterGUI list | ReporterGUI.list
reporterGUI reload | ReporterGUI.reload
reporterGUI debug [on / off] | ReporterGUI.debug

## Staff permissions

Permission | Description
------------- | -------------
ReporterGUI.receive | Permission to receive reports
ReporterGUI.exempt | Permission for ignore reports from players
ReporterGUI.bypasscooldown | Bypass waiting time between two reports. (ideal for VIP or staff)
ReporterGUI.exemptchatfilter | Bypass blacklist word on the chat.