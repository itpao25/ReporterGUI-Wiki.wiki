You can use this API for your personal plugin, using public classes provided by this page.

### Add a report
First of all, you have to import classes:<br />
`import it.itpao25.NMSReport.api.ReportManager;`

then:
```
ReportManager report = new ReportManager();
report.setReported(Player p);
report.setReason(String reason);
report.excute();
```

### External:
`import it.itpao25.NMSReport.api.Stats;` <br />

**List method**<br />

`HashMap<String, Integer> usersTopApproved(boolean server)` list of players who have made most reports (approved reports) <br />
`HashMap<String, Integer> usersTopReported(boolean server)` list of players which were reported more (approved reports) <br />
<br />
````String````: nickname of player<br />
````Integer````: number of reports<br />
<br />
Note: `boolean server ` allows to return with the reports only from specific server ("server-name" in config.yml), false allows to return with the number of reports for all servers
<br /><br />
**Single method**<br />

`Integer getReportApprovated(OfflinePlayer p)` number of reports excuted by player and approved<br />
`Integer getReportOwnApproved(OfflinePlayer p)` number of reports on the player and approved
