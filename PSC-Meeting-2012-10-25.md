2012 10 25 meeting
==================

**Format: IRC (\#geomoose on freenode, [webclient](http://webchat.freenode.net/))** **Time: October 25, 2012 [world clock](http://www.timeanddate.com/worldclock/meetingdetails.html?year=2012&month=8&day=30&hour=19&min=30&sec=0&p1=219&p2=202)**

Attendance
----------

-   *Brian, Jim, Dan, Jody Garnett, Eli*

Review of Tickets
-----------------

-   *Some tickets will probably have to be dev closed rather than reporter closed*
-   *Ticket party Thursday Nov 1 2pm central*
-   *Things I see as feature adds: \#49, \#56, \#66 (I think this already works), \#70, \#79 (Reference map), \#147 (Andrew haz patch), \#149*
-   *Bug fixes: \#68 (cursor indecisiveness) this may be unavoidable), \#101 (add "in" to query.php -- it's an add but IMO release oversight), \#153 (fix line-bearing calculation), \#164 (I need to modify the shapefile to test the "-" issue), \#170 (Patch coming? Issue with spaces)*
-   Cleaned up build system for extensions
    -   *Effectively allows custom GeoMoose builds*
    -   *site/includes.js*
    -   *extensions.\* namespace*
    -   *Old method (GeoMOOSE.UX) still supported*

2.6.1 release planning
----------------------

-   Possibly Nov. 2nd if ticket party goes well, code will be ready. Then testing and final packaging on Nov. 9th.

### OSGeo Live Update

-   -   I'd like to get 2.6.1 ready for OSGeo Live 6.5 which means we should shoot for a stable 2.6.1 release by January. The idea being we have an up to date version on the OSGeo Live for FOSS4G-NA

Incubation
----------

-   Review tasks from previous meetings, and [email thread](http://lists.osgeo.org/pipermail/geomoose-psc/2012-October/000008.html)
-   *1 + 4 in email are done, 2 (code contributor agreements) + 3 (comprehensive single place summary of incubation) remain*
-   *Code contributor agreement will probably be GM RFC - 4 modeled on [MapServer RFC7.1](http://mapserver.org/development/rfc/ms-rfc-7.1.html)*

RFC - 3
-------

-   Review Jim's work [RFC 3](http://geomoose.org/trunk/rfc/rfc-3.html) especially public api portion

Roadmap
-------

-   Outcome[[1]](../index.php?title=09_14_2012_Roadmap_Planning_Meeting)

Action items
------------

-   Action items should also make it to tickets in Trac to actually get done
-   See also: [Active tickets by milestone](http://trac.osgeo.org/geomoose/report/3)
-   ***Notes***
