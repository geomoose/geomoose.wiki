https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-07-15

### Attending
BrentFraser, jmckenna, klassenjs, theduckylittle, tchaddad

### Agenda

* Any 3.10 followup
* Upcoming 3.11 (Is this officially 4.0?)
* OGCAPI Support
* Side discussion on STAC and MapServer 8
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

- BrentFraser asks if any changes are needed for the user doc, and duck mentions that It would probably be good to add some additional how-tos: e.g. there is a new loading screen for services written in a way to make it so it can be overriden by the user. At least, that was the intention and it would be good to follow through on that and make sure that users know what can be done with this capability...

### OGCAPI Support

- Jmckenna asks if there are any thoughts on consuming the new OGCAPI: Features (WFS3) now coming out of MapServer 8.0 ?  Asks that we please keep that on back burner (especially as there may be a big bug in it now, when using database connections [there is a ticket for that] ).  Good to mention here, as lots using GeoMoose as their front-end for MapServer.

- Duck thinks Features API would be a good add, and relatively simple, but we need to see if OL has a CQL translator for the filters. If not it's a bit larger scope of work.

So overall, this is on the radar, and plenty of PSC +1 support expressed

BrentFraser also forwards this link: https://eccc-msc.github.io/open-data/msc-geomet/readme_en/ for general interest

### Side discussion on STAC and MapServer 8

* duck asks: Will MapServer list raster layers as STAC yet?
* klassenjs: Off the wall, It'd be nice to be able to add a layer to GeoMoose from STAC.
* klassenjs: MapServer would need a lot of additional information to fully fill in a STAC item.
* duck clarifies: for GM, being able to do <group title="whatever" type="stac-catalog" src="[stac url]"> would be an increasingly useful feature. There would still be some limits on what we could support. Some STAC catalogs are just locations of COGs. And we don't do direct COG streaming for a variety of really good reasons.
* jmckenna observes that COG-MapServer questions are increasing in frequency, so demand is there
* klassenjs observes  it would be nice to at least detect WMS resource links in a stac item. It could be a real mess reading the whole stac catalog at startup too.  I've got stac catalogs with 10,000s of items that are several levels deep.
* duck mentions that The "importing a catalog with 10k items" is a risk factor for the admin. COG preview in stac-browser performance is exactly why I don't want to add it to GeoMoose. I've done a few TIFF-in-the-browser implementations and it has been a rough-experience at best. CPU fan / system locking at worst.

### Code style changes

- Duck says he needs to write a proposal. Duck barely sleeps and his todo list length doesn't seem to change. Duck still needs to write the proposal to adopt prettier.

### FOSS4G 2022 reports if any...

For MapServer tidbits see:
- https://lists.osgeo.org/pipermail/mapserver-dev/2022-August/016859.html
- https://lists.osgeo.org/pipermail/mapserver-dev/2022-August/016865.html

duck mentions being interested in  Ivan's efforts with Gleo
