https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-10-15

### Attending


### Agenda 

- Updates on dependency upgrades (Node 16, Babel 7, Jest 27, Webpack 5, React 17)
  * Updating to Node.JS 16 LTS required other dependices to be brought up to date
  * The polyfills in recent versions of Babel to support Trident (IE11/old Edge) browsers are deprecated upstream.  As IE shouldn't be used for general browsing anymore, we will drop them.

- Expect the switch to MapServer 8 by default to happen soon.
  * Need to continue testing for seamless transition.
  * Already made minor Mapfile fixes to support MapServer 8.
  * In particular issues related to moving from Proj4 to Proj8 need to be examined.  Use of custom (non-epsg) coordinate systems, transformations involving multiple datums, and performance impacts are of particular interest.

- Issue Squashing
  * Recent PRs have been merged.
  * Scale PR needs more work yet.
  * Please review your issues and update them

- 3.8.1 Release
  * Expected Jan 2022 (no promises).

### Next Meeting
 [December 17th, 2021 (maybe?)](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-12-17)