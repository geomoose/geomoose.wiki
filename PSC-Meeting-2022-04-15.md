https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-03-18

### Attending
ELil, jmckenna, klassenjs, theduckylitte, blammo, tchaddad

### Agenda

* Quick calendar review for 2022 dates, other housekeeping
* Review of any 3.9 release issues
* Budget 
* Development priorities - "big rocks" that do not necessarily push towards a new version.
* Direction setting - future vision, what might a "4.0" look like. 

***
### Calendar review 2022 dates

Please review the remaining 2022 meeting dates and advise on any changes or milestones we should be planning for: https://github.com/geomoose/geomoose/wiki/PSC-Meetings

Review indicates that dates look ok, but we will drop the August meeting due to holiday conflicts and close proximity to SOTM and FOSS4G travel

### 3.9 issues reported since the 
Nothing major reported so congratulations on a great release!

### SharedGeo Funds for GM
blammo reported that SharedGeo's donation page has accumulated $3,100 in funds for GeoMoose that can be used however the group votes. 

Discussion:

duck suggests that that money be used to sponsor "the entirely unlovable task of upgrading to the latest version of React, Redux, and OpenLayers" (see last month's discussion on that topic here: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-03-18)

blammo suggests "canvasing the lists for ideas, wishlist items, and the go from there.  Another thought might be to simply sequester a percentage from all donations towards CORE development/upkeep"

ELil suggests " community (aka "popular") items should be funded by specific funders
unrestricted funds should go to drudge maintenance, upgrades, migrations, and other stuff that no one wil fund, or as matching funds"

klassenj agrees with funding infrastructure work that often gets ignored 

Shared Geo is fine with whatever the PSC decides. We just need to need let SharedGeo know the specific  payee's and tasks/deliverables, and they can move forward from there.  The PSC can consider these funds as unencumbered and free of restriction (to the GeoMoose PSC).  

### Missing Features discussion

theduckylittle opened up a brainstorming part of the agenda by asking "What feature(s) are we missing in comparison to the other "deploy and go" WebGISes?"

jmckenna says he watches GeoMoose and MapBender closely and while MB is quite a heavy install, it is quite feature-rich and popular with european municipalities.

Examples of MapBender features that are not in GM seem to include:

- "Zoom to Extent" 
- opacity/transparency "slider
- a "multiple projection" option

klassenj would like a time-slider (or way of dealing with temporal data), as he is dealing with a lot of time series data lately. +1 from tchaddad on that item. theduckylittle says this is a full on "project"

blammo would like to explore the idea of exposing a WMS/WFS catalog link from within a active GeoMoose session.  Something configurable from the MapBook possibly.  Authors of services might not want to serve up every layer for example, or might want to see some sort of grouping for multiple catalogs. 

theduckylottle - consume a STAC catalog? klassenj points out this upcoming event: https://www.ogc.org/ogcevents/cloud-native-geospatial-outreach-event

theduckylittle mentions that freshening up the workshop could help us as well, as a lot of people really use that as their introduction

tchaddad's pie in the sky project is some sort of configurable catalog plugin - e.g. link your GM to a specific catalog endpoint and let your users choose to add layers from there





