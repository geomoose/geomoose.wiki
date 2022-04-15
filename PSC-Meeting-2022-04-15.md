https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-03-18

### Attending
EliL, jmckenna, klassenjs, theduckylitte, blammo, tchaddad

### Agenda

* [Quick calendar review for 2022 dates](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-04-15#calendar-review-2022-dates), other housekeeping
* [Review of any 3.9 release issues](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-04-15#39-issues-reported-since-release)
* [SharedGeo Funds for GM](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-04-15#sharedgeo-funds-for-gm)
* [Missing Features discussion](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-04-15#missing-features-discussion) 

***
### Calendar review 2022 dates

Please review the remaining 2022 meeting dates and advise on any changes or milestones we should be planning for: https://github.com/geomoose/geomoose/wiki/PSC-Meetings

Review indicates that dates look ok, but we will drop the August meeting due to holiday conflicts and close proximity to SOTM and FOSS4G travel

### 3.9 issues reported since Release
* Nothing major reported so congratulations on an apparently great release!
* duck is glad the upgrades went well for folks, since the webpack 5 upgrade did change the packaged products a bit

### SharedGeo Funds for GM
blammo reported that SharedGeo's donation page has accumulated $3,100 in funds for GeoMoose that can be used however the group votes. 

**Discussion:**

* duck suggests that that money be used to sponsor "the entirely unlovable task of upgrading to the latest version of React, Redux, and OpenLayers" (see last month's discussion on that topic here: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-03-18)

* blammo suggests "canvasing the lists for ideas, wishlist items, and the go from there.  Another thought might be to simply sequester a percentage from all donations towards CORE development/upkeep"

* EliL suggests " community (aka "popular") items should be funded by specific funders
unrestricted funds should go to drudge maintenance, upgrades, migrations, and other stuff that no one wil fund, or as matching funds"

* klassenj agrees with funding infrastructure work that often gets ignored 

Ultimately, SharedGeo is fine with whatever the PSC decides. We just need to need let SharedGeo know the specific  payee's and tasks/deliverables, and they can move forward from there.  The PSC can consider these funds as unencumbered and free of restriction (to the GeoMoose PSC).  

### Missing Features discussion

theduckylittle opened up a brainstorming part of the agenda by asking "What feature(s) are we missing in comparison to the other "deploy and go" WebGISes?"

* _from previous in the discussion, duck's biggest bogey is **making the filters consistent** and **un-complicating the logic for custom services**. Right now, our render chain was written to allow for some really neat tricks (like multiple service results at the same time) but I don't think that is valuable. It'd be a big code change to unwind (since I've piled hack-on-hack) but there are some notable performance improvement opportunities there._

* jmckenna says he watches GeoMoose and MapBender closely and while MB is quite a heavy install, it is quite feature-rich and popular with european municipalities.

* Examples of MapBender features that are not in GM seem to include:
    - **Zoom to Extent** 
    - opacity/**transparency slider** (improvement over our current UI element)
    - a **change projection** option

* klassenj would like a **time-slider** (or way of dealing with temporal data), as he is dealing with a lot of time series data lately. +1 from tchaddad on that item. theduckylittle says this is a full on "project"

* blammo would like to explore the idea of **exposing a WMS/WFS catalog link ** from within a active GeoMoose session.  Something configurable from the MapBook possibly.  Authors of services might not want to serve up every layer for example, or might want to see some sort of grouping for multiple catalogs. He has been doing a lot of CAD integration lately, and this would help with that sort of thing. some simple HTML development would also benefit.

* is that like **consume a STAC catalog**? klassenj points out this upcoming event: https://www.ogc.org/ogcevents/cloud-native-geospatial-outreach-event

* theduckylittle mentions that **freshening up the workshop** could help us as well, as a lot of people really use that as their introduction

* tchaddad's pie in the sky project is some sort of **configurable catalog plugin** - e.g. link your GM to a specific catalog endpoint and let your users choose to add layers from there

* EliL thinks that GM is fairly feature complete.  Where I see could be improved is more complete version updates.  Often some aspects get dropped in new versions (e.g. **pop-ups**)

* blammo's other biggie wish item, is to **link in a 3D view** of some sort for initializing a new view from a GeoMoose Lookup.   This is probably more of a small linking project unto itself, but with a starting connector for grabbing a 2D extent from, it would be easier to build location interfaces into other systems.

* klassenj points out that this is sort of already there, as it is the same thing as **jump to external map** (duck confirms that this is working in GM 3.9)

* blammo is interested in a **hand off to a respective 3D interface** - The user would need to have their respective 3D interface handy and ready to link of course, not thinking about a full on 3D viewer (for GeoMoose - unless there are other like minds out there). We have a bunch of LIDAR and CAD modeling stuff for example that I would like to be able to link to and visualize in a 3D space.

* klassenj suggests something that integrates 2D datasets into a 3D environment better. Like merge OpenLayers and Potree and wrap it in GeoMoose but duck points out that that is sort of like Cesium

* tchaddad - one of the less talked about GM strengths are the printing options - so some sort of **improved legend printing** might be a useful target 

_**Possible follow-up from this discussion:**_ create a wiki page for tracking both the [glamorous and un-glamorous wishlist items](Glam-and-not-so-Glam-Wishlist-items) so that when funds are available we have a ready bucket to pull from

Meeting adjourned at 1 hour - see you next month!

