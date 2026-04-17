PSC Meeting 2026-04-17

https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-03-20](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-03-20)

### Attending
EliL, jmckenna, chuges, theduckylittle, tchaddad, blammo


## Agenda

* GeoParquet 3.x Support Status
* GitHub responsible disclosure 
* AI/LLM Policy 
* GeoMoose 3.15.1/3.16 release?
* vote on motions for "new" PSC members

***
### Next Meeting
May 15, 2026


### GeoParquet 3.x Support Status

duck noted 2 follow up items on the geoparquet work and a 3rd that was working for purposes of development but was tricky in deploy. 

* Fix the webworker import
* Document how the file was made
* Include the file in the demo data github repo

Using a Web Worker helps substantially cut down on the load time/CPU wait for the user. It feels way more magical, and long term, will let us do more efficient things with rendering.

Lots more discussion on parquet (to be summarized...)

### GitHub responsible disclosure 

(Security.md, etc, https://trac.osgeo.org/osgeo/ticket/3551)

A security list has been set up. PSC members on the list should have received an email "Test Message"  4/16/26 2:29PM from Jim, please confirm receipt. Another sent today for those that cannot confirm the earlier email. 

GiHub security vulnerabilities tool - when a user initially files it there, only the OWNER of the GitHub repo is notified AND has access to that ticket
they must actually then add "GeoMoose-PSC' team as a "collaborator in that ticket.

klassenjs will establish @GeoMoose-PSC as a team in Github to make these notifications more visible

### AI/LLM Policy 

(https://lists.osgeo.org/pipermail/discuss/2026-April/040349.html)

### GeoMoose 3.15.1/3.16 release?

 There have been a lot of fixes lately.  Is it time for a release? 

Some agreement that we have enough for a release ahead of GeoParquet additions but some debat on if #975 should be included

### vote on motions for "new" PSC members

2 motions for new PSC members were sent to the PSC mailing list in advance of the meeting today. PSC members should add their votes to those threads as soon as possible!