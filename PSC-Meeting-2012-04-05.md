2012 04 05 Meeting
==================

**Format: WebEx, Go2meeting, or IRC (\#geomoose on freenode, [webcliet](http://webchat.freenode.net/))**


Review previous action items
----------------------------

-   [2012\_02\_23\_Meeting\#Action\_items](2012_02_23_Meeting#Action_items "2012 02 23 Meeting")
-   ***Notes here***

2.6 progress (tickets, fixes, testing, feedback, etc)
-----------------------------------------------------

-   ***Should release soon***
-   ***Follow up with 2.6.1, 2.6.2***

### Testing, reporting, etc workflow (Trac Status meanings and use)

-   Dan seems to be accustomed to a workflow in which you work on something and set the status to 'testing', upon confirmation that it is 'working' the reporter will change the status to 'closed'. Is that about correct?
    -   If so, it requires active participation by the reporter which can be good (get them more involved, also evaluated by reporters perspective) or bad (lazy people will leave tickets hanging open).
-   Many of the things I report in other projects are handled differently. In all the tickets where you fixed it, you would change the status to 'closed'; the reporter and any cc's would get an email that it was closed, they can then check it and add a comment confirming that and leaving the status as 'closed' (this is optional, they could also do nothing and take your word for it), if they check it and it is not fixed, they can change the status to 'reopened' and make a comment. Trac will email the owner and they can take appropriate action.
-   We should probably all discuss the workflow that we want, web meeting may be best for this (to see Trac options).
-   The method probably doesn't even matter, we just need to all jump on board and publish it in the faq, probably here, [GM FAQ\#bug](http://geomoose.org/trunk/docs/faq.html#how-should-i-report-a-bug)
-   For 2.6, Dean and Dan drafted the below:

*SOP for 2.6 Beta Testing*

1.  Brian gets the trunk demo updated then testers will do the following:
2.  Open Demo - <http://gmtrunk.houstoneng.net/>
3.  Open Tickets and "login" - <http://trac.osgeo.org/geomoose/report/1>
4.  Open Ticket and read status/notes
5.  Replicate original problem as reported in the ticket. When reporting on the ticket please include what demo (site) you are using to test, what browser and version you are using. Try to do your testing with multiple browsers (ie: IE8, Firefox, Chrome, etc.)
    1.  If the problem is fixed then:
        1.  Change the status to "fixed"
        2.  Add to the history and record what steps you followed to ensure that bug was "fixed"

    2.  If the problem is not fixed the change then:
        1.  Change status to "assigned"
        2.  Add message saying "Um, still a problem"
        3.  Add to the history and record what steps you followed to demostrate that the problem still exists.

    3.  If the problem causes new issues then:
        1.  Do as above (If the problem in not fixed the change then:)

6.  If you find new bugs or "small enhancement" during the testing then create a new ticket. When filling out a ticket identify the priority, component (as best you can - don't worry about it, version is 2.6 and milestone is 2.6, identify if it is a defect or enhancement). Please include the demo used, browser used, and specific steps used to replicate the problem. Also remember, it is always good to test in multiple browsers.

-   ***Workflow is as suggested as SOP for 2.6***
-   ***Add status of testing***
-   ***Give reporter a reasonable amount of time to respond then close it anyway***

### Trac notifications

-   Trac is not emailing people when comments are added or status change.
-   I will work on getting that fixed, looks to be in Trac.ini which will go through SAC.
-   Trac notifications will make any workflow more feasible.
-   ***Notes here***

Demos
-----

-   It seems that we are going to run two demo machines (one MS4Wbased, one linux).
-   I think that Dan and Jim were talking about making the linux one automatically updating to trunk.
-   Should the MS4W one be latest recommended MS4W and latest GMstable?
-   This goes back to the testing, reporting, etc. Then people can report bugs in the latest stable, and then it can be fixed and tested in the trunk demo.
-   We may want to consider DNS entries to make (hypothetical urls) <http://www.geomoose.org/demo/trunk/geomoose.html> and <http://www.geomoose.org/demo/stable>[or geomoose\#\_\#]/geomoose.html if we go the two demo (trunk/stable) route.
-   To report a ticket, you would need to be able to give directions to demonstrate the issue on one/both of these demos and/or give a link to a publicly accessible url demonstrating the problem.
-   ***We decided to host two demos for now***
-   ***Latest MS4W running stable and trunk***
-   ***Dan and Brian to work out DNS and urls***
-   ***WFS-T functionality to not be enabled/displayed on website demo and distributed demo, unless we can find a kindly WFS project to allow us to also use their WFS-T they have in the wild***
-   ***Dan did GeoServer setup documentation for WFS-T***
-   ***Brent to Document Tiny-OWS***

Documentation
-------------

-   I'll work on this.
    -   The approach I would take is that I'll do whatever I need for myself or glean from the list due to frequent posts. I'll also accept documentation in any format from the email list or elsewhere and format it and push it to the website. I'll also endeavor to help anyone interested in directly contributing to the website (that means less work for me, so I'll actually go to great effort to help you individually in any way that you want so that is it working for you. Help with svn, machine and program configs, sphinx, etc).
    -   I also set myself as the default owner of tickets in the 'website' and 'Docs' components. I'll try to do most of the tickets that come in on that (I've been slow to set up GeoServer so that I can then write the documentation, and Dan has done much of the work on that).
    -   Although not linked from the website (as it is part of RFC2), there is an faq, <http://geomoose.org/trunk/docs/faq.html> Once we formalize what our testing and reporting procedure is, I'll update this, <http://geomoose.org/trunk/docs/faq.html#how-should-i-report-a-bug>
-   Help always appreciated.
-   ***Need to document mapbook.xml options, perhaps automated methods***
-   ***Maybe add some images***
-   ***Outline of documentation needed, MapServer provides good index***
-   ***How to convert demo to your site--\>getting started documentation***
-   ***Dean will work on getting started demo***
-   ***Eli will get Dean's stuff on website***

PSC Meeting scheduling
----------------------

-   ***We talked about Release Schedule instead, carry over to next meeting***

Action items
------------

-   Action items should also make it to tickets in Trac to actually get done
-   See also: [2012 02 23 Meeting\#Action\_items](2012_02_23_Meeting#Action_items "2012 02 23 Meeting")
-   ~~***Dan to send Trac.ini configs to OSGeo SAC for new status of testing*** see also~~ [~~\#59~~](http://trac.osgeo.org/geomoose/ticket/59)
-   ~~***Dan to also otherwise work on Trac.ini configs see also***~~***[~~ticket \#876~~](http://trac.osgeo.org/osgeo/ticket/876)***~~see also~~ [~~\#59~~](http://trac.osgeo.org/geomoose/ticket/59)
-   ***Dan to unzip some supporting libs so that \_dev.html works without interaction by user*** see also [\<strike\>60](http://trac.osgeo.org/geomoose/ticket/60)
-   ***Brent to Document Tiny-OWS***
-   ~~***Dean will work on getting started demo***~~
-   ***Eli will get Dean's stuff on website*** see also [\#57](http://trac.osgeo.org/geomoose/ticket/57)
-   ~~***Eli will get Dean and Dan's how to test SOP on website*** see also [\#64](http://trac.osgeo.org/geomoose/ticket/64)~~
-   ~~***WFS-T functionality to not be enabled/displayed on website demo and distributed demo, unless we can find a kindly WFS project to allow us to also use their WFS-T they have in the wild\<--Eli and Dan to work on this*** see also [\#63](http://trac.osgeo.org/geomoose/ticket/63)~~
