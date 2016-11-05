<br />
## How to configure Reportergui with Slack?
1. Go here: https://my.slack.com/services/new/incoming-webhook and login into your Slack account
2. Select your channel and go to next step (click the button submit)
2. Copy your link "Webhook URL"
3. Go into config.yml and set the param correct<br />
Example: <br />![ScreenShot](http://i.imgur.com/VZAKQmi.png)
3. Set the final configuration
``` 
  slack:
     enable: true
     uri: https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX
     name-bot: ReporterGUI
     channel: '#general'
     icon_emoji: ''
     message:
     - Player reported [to]
     - by [from]
     - for [reason]
     message-general:
     - 'Problem reported by [from]'
     - 'reason: [reason]'
```
1. Start using Slack integration:<br /> ![Screenshot](http://i.imgur.com/QwvNS9q.png)