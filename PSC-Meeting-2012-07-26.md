2012 07 26 Meeting
==================

**Format: IRC (\#geomoose on freenode, [webclient](http://webchat.freenode.net/))** **Time: July 26th, 2012 [world clock](http://www.timeanddate.com/worldclock/meetingdetails.html?year=2012&month=7&day=26&hour=19&min=30&sec=0&p1=219&p2=202)**

Secretary
---------

-   Brian is out, Eli is facilitating, Duck is acting secretary.

Attendance
----------

-   Duck
-   Eli Adam
-   Brent Fraser
-   Bob Basques
-   Dean Anderson

Review previous action items
----------------------------

None under review.

2.6 Release and 2.6.1 planning
------------------------------

-   2.6 has been released!
-   List indicates lots of use, some issues
    -   Trac contains patches which need addressed.
-   Extension building / including documentation. This will require getting Windows-build ".bat" files working.
    -   Motivated by wanting to dynamically add elements like DataGrid.
    -   Created ticket \#128, <http://trac.osgeo.org/geomoose/ticket/128>
    -   No particularly controversial tickets found in Trac. Many have patches that should be implemented. Estimates on a half-to-full day of work to implement.

-   Need for a Roadmap meeting was identified. Date TBD. Will schedule over email and announce to list.

Test suite?
-----------

-   Primitive systems like: bash, curl/wget, and diff?
    -   Get url and parameters with curl or wget like [query ownername anderson](http://www.geomoose.org/demo/php/query.php?comparitor0=like-icase&comparitor1=gt&dojo.preventCache=1343248361624&fieldname0=OWNER_NAME&fieldname1=FIN_SQ_FT&highlight=true&layer0=parcels%2Fparcels&mode=search&operator1=or&template0=itemquery&value0=anderson&value1=)
    -   Has known correct xml response (click the link, not pasting here)
    -   diff the expected and returned result to determine pass/fail
-   What can be tested like this?
-   What can't be tested like this? How to test those?
-   Other ideas? Better methods that are less primitive, easier to maintain?
-   [Browsershots website](http://browsershots.org/) to see website in many OS/browser combinations

-   Duck mentioned Watir, <http://www.watir.com>, Eli has promised ASCII Art gifts for IE testing on Duck's machines.

Incubation
----------

-   Very close and Incubation committee would like to move us to graduation and focus on other projects
-   A few things, [[1]](http://geomoose.org/wiki/index.php/GeoMoose_Incubation_Status), [[2]](http://lists.osgeo.org/pipermail/geomoose-users/2012-May/004016.html), [[3]](http://www.osgeo.org/incubator/process/project_graduation_checklist.html),
-   Outstanding tasks:
    -   The project code, documentation and data has been adequately vetted to assure it is all properly licensed, and a copyright notice included. - I think we are done with data review now, not sure if it got officially noted though.
        -   Need to create an "AUTHORS.rst" or similar in SVN.
    -   The project maintains a list of all copyright holders identified in the Provenance Review Document.
    -   All code contributors have agreed to abide by the project's license policy, and this agreement has been documented and archived.

Annual Report for Journal
-------------------------

-   Could give short annual report, see [template](http://wiki.osgeo.org/wiki/Annual_Report:_Software_Project_Report_Item_Template)
-   EliL will circulate a draft on the mailing list.

OSGeo Live
----------

-   Coming out soon
-   Dean updated QuickStart to 2.6 in our tree, I helped to structure this into a hopefully dual purpose document (GeoMoose website and OSGeo Live DVD), overview not done, also not in Live DVD tree
-   Need to touch base with Jim, who has done the bulk of that work.

Action items
------------

-   Action items should also make it to tickets in Trac to actually get done
-   See also: [Active tickets by milestone](http://trac.osgeo.org/geomoose/report/3)
-   ***Notes***
