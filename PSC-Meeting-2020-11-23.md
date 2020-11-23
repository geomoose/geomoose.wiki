
## GeoMoose PSC, November 23rd, 2020

## Attending
Duck, Jim, Brent, Eli, Jeff, Tanya

## Agenda 
in no particular order:

- Time for a 3.6.3 (or 3.7.0) release?
- CI builds/Travis .com move
- Editing RFC - https://www.geomoose.org/rfc/rfc-8.html
- PSC Chair assistance - shared/distributed duties
- budget 2020 and budget 2021 to the end of the agenda

***

### Release

We are planning a release! 
- The version is 3.6.3... 
- Duck to check the diff to get a better idea of what is included. 
- Jim has made 3.6.3 and 3.7.0 milestones.  Right now 3.6.3 just has [#601](https://github.com/geomoose/gm3/issues/601) and [609](https://github.com/geomoose/gm3/issues/609), so please add others as need be
- We need to fix the documentation index, currently makes the project look very sparsely documented. Brent made good progress, but more needs to be done to daylight what exists
- looks like moving back to Sphinx is the preferred way to go, which has a bonus of returning us to versioned docs. Jim thinks sphinx infrastructure from 2.9 is still in place on docs.geomoose.org, so could be relatively easily refreshed
- Jim has made a [#610](https://github.com/geomoose/gm3/issues/610) as a placeholder for the docs stuff

### CI builds/Travis .com move

There is an important change to Travis, explained here: https://lists.osgeo.org/pipermail/mapserver-dev/2020-November/016302.html
- @jmckenna made the actual move to travis-ci.com for MapServer project  
- you can see now at https://travis-ci.com/github/MapServer   (notice the '.com')    
- Feedback: great support and help by travis, easy move.    
- MapServer also now uses the OSGeo budget for 1-concurrent-build plan, $69/month = 828/year.          
- Since so much of MapServer and docs are tied to Travis this makes sense

Another option is to switch to Github Actions now, as QGIS/GDAL EvenR is in the midst of doing this for GDAL, he's spent at least 7 days on the move thus far...

It is noted that while we don't necessarily have a large amount of outside contributions, developer gravity is still likely at GitHub. Long term we can't expect that free tools will remain free, so making a decision on where to be should not be entirely based on cost. Currently if you run out of free hours, you need to request another free batch.

- Duck will do some follow up
- First checking against a personal/free account to make sure what we expect is working 
- then take a look at the .com costs and migrations
- he will email a short report to the PSC mailing list

### Editing RFC

Duck and Brent have put together: https://www.geomoose.org/rfc/rfc-8.html

In general it looks good - various clarifications were discussed and Brent will take the lead to clean up the wording, and a thread will be open on the mailing list to finalize wording and lead to an eventual vote.

### Budget 2020/2021

**Consideration for 2020 budget:**
*We have not yet used any of our 2020 budget, and so Eli is in favor of using some of our 2020 budget for release process, hosting, and system administration, as has been completed by Klassenjs for years. Duck stated that he has had some sponsored work this year to cover his time. Eli says he will compose a motion and forward it to the mailing list for a vote.

**Considerations for 2021 budget:**
* Any new costs for Travis / Github will likely mostly land in 2021 budget, as 2020 is almost over.

### PSC assistance

Duck has express a need for some assistance with PSC tasks such as meetings and whatnot. Tanya and Eli are both up for helping. Suggestion is that we initiate an every other month schedule, and move to quarterly once we've caught up on our PSC task backlog.

The proposal would put our next PSC meeting toward the end of January 2021. Tentative agenda for that January meeting would be:

- 2021 budget, 
- next steps on RFC (assuming vote is complete), and 
- other 2021 plans in general

Tanya to send a placeholder to the list for the January 2021 meeting, and eventual Doodle.