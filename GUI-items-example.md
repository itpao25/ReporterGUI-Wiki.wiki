## Sample configurations for the items in the gui
These examples can be set via [https://gist.github.com/itpao25/0885f3a9875bbcfc1ef6#file-config-yml-L46](https://gist.github.com/itpao25/0885f3a9875bbcfc1ef6#file-config-yml-L46), under the heading "item"
***


## Actions

* **close** - this action allows you to close the gui, then return to game

 ```
   close: 
     slot: 26
     action: close 
     name: '&c&lClose'
     lore:
     - '&cBack to the game'
     id: '35:14'
     amout: 0
 ```
* **report** - send a report (default)

 ```
   use-killaura: 
     slot: 0
     action: report
     name: '&c&o&lUsing killaura'
     lore:
     - '&c>&9>&c> &2&oReport this player for use killaura'
     id: 347
     enchant: KNOCKBACK, 2
     amout: 2
 ```

## Item & lore
You can customize the items, through lore and id. <br />
Reportergui also supports sub id, eg _35:14_ for colored wool

![](http://i.imgur.com/IQJCQ38.png)
## Reason
With the type of action _report_, it's possible set a motivation for the report<br />
Example:
`motivation: Usage killaura`<br />
### Variable for report

* %playertarget% - returns with the name of the player reported
* %fromplayer% - returns with the name of the player who execute the report
* %reason% - returns with the reason of the report
* %coord_from% - returns with coordinates of the player who execute the report
* %coord_reported% - if the player reported is online, returns with it coordinates
* %world_reported% - if the player reported is online, returns with the name of world where is the player
* %world_from% - returns with the name of world where is the player who execute the report

<br />
Example:
`motivation: 'it is doing a grief (%coord_reported%)'`
<br /> Output: 
`IPv4 it was reported by itpao25 for is doing a grief (plot_world : 120x : 72y : -83z)`