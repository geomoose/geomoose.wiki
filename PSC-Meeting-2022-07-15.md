https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-05-20

### Attending
blammo, jmckenna, tchaddad, klassenjs, theduckylittle, EliL

### Agenda

* Release of 3.10, followup
* Upcoming 3.11 (maybe this is really 4.0?)
* Code style changes
* "Round of Design" idea from back in May
* MapServer 8 update

***

### Release of 3.10, followup

3.10 was pretty small changeset wise, and there are 2 bugs remaining. A 3.10.1 will likely be ready next week to resolve those.
Jeff has added 3.10 to the MS4W base installer

Jeff calls attention to upcoming PROJ_LIB versus PROJ_DATA changes:
https://github.com/OSGeo/PROJ/pull/3253


### Upcoming 3.11 (maybe this is really 4.0?)

Big changes:
-  Migrating to the latest versions of React & Family. React 18 actually better supports our "multi root" or "multi portal" model of working with DOM trees.
- Then adopted the Redux Toolkit which makes some opinionated changes to the way redux actions work but it eliminates a lot of repetitive code and makes asynchronous actions work better.
- That enabled me to re-work how the query subsystem works (aka, the Service Manager). Almost all of the query-related code is now OUT of the map and isolated into smaller more testable bits.
- I got real froggy and updated the "waiting state" of the ServiceManager and now has an animated SVG geomoose logo that "jumps" while loading your results. :')

See https://github.com/theduckylittle/gm3/pull/3 for some details

That query refactor will also, or should mostly, eliminate the various service->service->service issues with changing tools.
This will also make it so that filters set in the grid are honored on the map and in the results list.
And so far, Duck hasn't had to change a single line of code in app.js to make it work. Or any of the services.

There was some discussion about setting up a new branch on demo.geomoose.org, and how best to do that.


### Code style changes

See this previous thread on the mailing list: https://lists.osgeo.org/pipermail/geomoose-psc/2022-June/000985.html

Duck would like to switch to the new stricter linters. He will update the style guide to reflect the proposed changes and we will then have a vote on the list. He will also likely do it on the new 3.11 work so that it all comes together as one thing, rather than doing it on the main and then trying to merge.

### "Round of Design" idea from back in May

See an initial discussion on the designer option on the mailing list here: https://lists.osgeo.org/pipermail/geomoose-psc/2022-April/000965.html

Duck would still love to do this but has not had much time to engage on it yet. Did some minimal inital outreach but no bites yet. Seems like we can kick this to winter and revisit then, but the general priorities for this item remain:

A better "Walk up" experience so to speak, the goal is a cleaner UI

* screens that mock up what the catalog should look like,
* how the grid should present itself, and how the map should interact.
* Bonus would be a: Cohesive font and color palette. That makes it way into the map as well.

### MapServer 8 update

An unofficial beta is available public beta2 is almost ready, that will contain docs, announcement

jmckenna spent  much effort for beta1 to upgrade all CI process, on Travis and GitHub action, and also enable PHP unit testing for mapscript. Each mapscript object is now tested, for every build, on Travis and GitHub action, for PHP. All running smoothly now. This was a much needed, large and valuable effort so big thanks to Jeff for that work.