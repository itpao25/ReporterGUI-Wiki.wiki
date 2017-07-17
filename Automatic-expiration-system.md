#  Set up

It's possibile set the reports as expired after X minutes they have been sent.<br />
First of all, you must activate the function from the config.yml:
```
# Task to check expired reports
task-expire-time:
    enable: true
    # time to check all active reports (in minutes)
    delay: 5
```
Reload the plugin.
![Screenshot](https://image.prntscr.com/image/6vkNmdZeQfKW4tM5L0f2rg.png)

Next, you must configure each item. (Only the items with the option 'expire-time' will be able to use reports with this feature).<br />
More info: https://github.com/itpao25/ReporterGUI/wiki/GUI-items-example#option---auto-expiration-expire-time

Note:
The Automatic expiration system only check reports with the status "OPEN".<br />
No reports will be deleted, but set as expired.