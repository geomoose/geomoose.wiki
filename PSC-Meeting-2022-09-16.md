https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-07-15

### Attending
BrentFraser, jmckenna, klassenjs, theduckylittle, tchaddad

### Agenda

* Any 3.10 followup
* Upcoming 3.11 (Is this officially 4.0?)
* Code style changes
* FOSS4G 2022 reports if any...

***

### Any 3.10 followup

theduckylittle did an unadvertised 3.10.1 release that resolved a few lingering 3.10 bugs. jmckenna will be adding 3.10.1 to ms4w page. Many other good issues recently submitted by chughes will also be addressed but likely in 3.11

### Upcoming 3.11 (Is this officially 4.0?)

Lots of exciting stuff: all the major libraries have been upgraded to nearly their latest versions. OpenLayers was on 6.14 and will need revisited as there were breaking changes in 6.15 (but 7.x is closely related to 6.15 so it shouldn't be a big jump to get to there).

It adds some major internal fixes and simplifications: The entire layer-query stack has been rewritten to be a substantially simpler, more understandable to read, and more consistent. We're using redux-toolkit now to standardize how actions and reducers are structured. It reduced 100s of lines of broiler plate *and* efficiently enabled us to use selectors (a redux "cached" query). Those selectors let the map, grid, and list of features now have a single source of truth for what should be rendered based on the users filters.

The grid gets a bunch of improvements but the biggest one is virtualization. That means only the feature visible in the rows are rendered. It's like a 100x faster to render especially on larger datasets.

Lots of little CSS tweaks to make things more consistent and a new better "loading" screen for service results.

Items like the sort issue reported here https://github.com/geomoose/gm3/issues/740 are definitely fixed in the 3.11 branch.
There are a few feature requests to finish up, and they will be addressed in this branch. 

And all of this comes without needing to change anything in app.js or mapbook.xml

BrentFraser asks if any changes are needed for the user doc, and duck mentions that It would probably be good to add some additional how-tos: e.g. there is a new loading screen for services written in a way to make it so it can be overriden by the user. At least, that was the intention and it would be good to follow through on that and make sure that users know what can be done with this capability...

### OGCAPI Support

Jmckenna asks if there are any thoughts on consuming the new OGCAPI: Features (WFS3) now coming out of MapServer 8.0 ?  Asks that we please keep that on back burner (especially as there may be a big bug in it now, when using database connections [there is a ticket for that] ).  Good to mention here, as lots using GeoMoose as their front-end for MapServer.

Duck thinks Features API would be a good add, and relatively simple, but we need to see if OL has a CQL translator for the filters.

### Code style changes

TBD

### FOSS4G 2022 reports if any...

TBD
