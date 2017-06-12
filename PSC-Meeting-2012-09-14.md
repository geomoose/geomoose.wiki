09 14 2012 Roadmap Planning Meeting
===================================

Background
----------

Planning Meeting Scheduled for 09/14/12 - 12-4 Central time (<http://www.timeanddate.com/worldclock/meetingdetails.html?year=2012&month=9&day=14&hour=17&min=0&sec=0&p1=219&p2=202&p3=55>)

Format: People in MN can gather at Houston Engineering office in Maple Grove, MN. Others can participate via TeamViewer Web Meeting and an HEI conference call line.

Ground Rules
------------

-   No coding

Agenda Topics
-------------

1) Review some of the decisions and good progress we've made since the F2F at FOSS4G 2011.

-   What's working well?
    -   *OSGeo Trac and svn, PSC Meetings, Other infrastructure (website, online demo, auto updates), extension options, lots of users rapidly adopting new release, user interaction, momentum*
-   What could use improvement?
    -   *Integrate extensions into build system more, some emails get neglected, testing (auto), momentum(sometimes pending things sit for a long time), funding*

2) Establish a policy on underlaying library upgrades. Distribute to user community.

-   OpenLayers (latest Stable)
    -   *Could probably go to 2.12 without too much api revision, also prettier*
-   Dojo (1.8/latest Stable) Also: [dojo openlayers module](http://dojotoolkit.org/reference-guide/1.8/dojox/geo/openlayers.html)
    -   *Legacy loader going away in newer dojo stuff*
    -   *build system changing too*
    -   *1.7 has some intermediate aspects of both 1.6 and 1.8*

2.5) **Topic description needed here**

-   -   *~~Quick~~ discussion on service language, location/organization, integration, demo*
    -   *discussion on decoupling of service side and client side*
    -   *WPS?, Wrap OGR + shapely/GEOS, something else?*
    -   *Print quality*
    -   *Move services/php into demo*

3) Extensions, documentation of extensions

-   Where do configuration parameters go that are needed/used by extensions.
    -   *global variables, name spaced,Need to document preferred approach*
-   How do extensions fit into the build system
    -   *New/current build system has some difficulty that needs accommodation/tinkering*
-   When should something be an extension versus proposed adding to core functionality
-   Other
    -   *Dan and Jim thinking about writing better documentation*
    -   *Name space to geomoose to allow others?*
    -   *Jim working on CSW query*

4) Deployment strategies

5) Design approach for returning vector graphics from services (like query.php and select.php)

-   -   *General goal of increase vector interaction*
    -   *Trailed into mobile discussion (see below)*

6) Other Design discussion

-   AMD-stlye class definitions
    -   *Covered some in Dojo discussion*
    -   *Data Grid*
    -   *Break MapScript addiction?*
    -   *Possibly a couple days of work plus testing bug failouts*

7) Modernizing the Demo

-   Integrated Search See also: [deceptively subjected thread where this was discussed on mailing list](http://lists.osgeo.org/pipermail/geomoose-users/2012-August/004289.html), [see metric 3 about Lucene](http://mapbrief.com/2012/08/01/how-the-public-actually-uses-local-government-web-maps-metrics-from-denver/), and we already have a [SQLite](http://www.sqlite.org/fts3.html) dependency
    -   *Demo mostly represents what we want*
    -   *Wow factor?*
    -   *Old school turn off?*
-   More useful demonstration of default services
-   Integrating table-based results
-   Combine identify and select? (I like that you can identify 20 layers, I like that select highlights). Hover popups?

8) Test suite

-   Crude bash and diff
-   Other test apps more designed for this [see also July PSC meeting](http://geomoose.org/wiki/index.php/2012_07_26_Meeting#Test_suite.3F)
    -   *Checklist for volunteers to do?*
    -   *Long term auto testing for services and javascript*
    -   *Discussion on components of testing UI, Services, JavaScript*

9) Versioning

-   Previous discussion on adopting existing standard
-   From [2012 08 30 Meeting\#Review\_of\_Tickets](2012_08_30_Meeting#Review_of_Tickets "2012 08 30 Meeting"), also includes version support (i.e. 2.2, 2.4, etc)

10) Documentation status / needs

11) Promotion of GeoMoose

-   -   *Buttons rule*
    -   *Conferences, discussion of commercial support on website*

12) Round table discussion of new enhancements planned or available funding

-   -   *Publicity promotes collaboration*
    -   *Jim working on CSW search, goes in tab, link for metadata, download, add to map. Almost all JS/dojo (proxy and re-projection)*
    -   *Jim working on GeoJSON feed that updates vector layer in OpenLayers, updates changes, adds new*
    -   *Jim has extension for config/difference from main GeoMoose thing - more a method. Similar with css too.*
    -   *Jim Rails/Postgresql configuration that dynamically generates .map and mapbook.xml on the fly*
    -   *Houston working on bookmark, basemap buttons, vector interactivity, and zoom to x,y coord*
-   Other future ideas
    -   *Multiple maps*
    -   *3D has multiple interested parties*
    -   *Mapbook being more dynamic?*
-   general funding mechanism? (i.e. lots of user organizations could give a general \~\$500 contribution)
    -   *Clear Road map to make general contributions to could get more interest. PostGIS has done some of this. Two or more approaches: PSC controls funds, or independent contractors*

13) Mobile?

-   -   *Phone vs tablet - touch vs mobile*
    -   *multiple views?*
    -   *Could lead to entirely new UI*

14) If we have excess time or need things to spur thought: [Open tickets by Milestone](http://trac.osgeo.org/geomoose/report/3)

**Roadmap Goals**

- 2.6.1 - October

- 2.6.2 - End of Year

- 2.8 - 2013

-   2.6.1 - Upgrade to latest stable OpenLayers
-   2.6.1 - Standardize Extension Configuration
-   2.6.2 - Improve Extensions/Build
-   2.6.2 - Check for built-in touch friendly support (tablets, using existing UI)
-   2.6.2/2.8 - Increase Vector Interactivity In Core

  - query.php, select.php, datagrid, highlighting, popups, cache results parameter

-   2.8 - [LT] Switch to AMD Loader, Dojo 1.8/1.9
-   2.8 - Mobile UI / Smart phone
-   2.8 - Mapscript Rehab / Review services design
-   2013 - Automated Testing ("Watir")
-   2013 - Unified Search tool
