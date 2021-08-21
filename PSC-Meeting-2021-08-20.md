## GeoMoose PSC, August 20th, 2021

### Location
https://web.libera.chat/?channels=#geomoose

### Attending
BrentFraser, jmckenna, klassenjs, EliL, blammo, tchaddad

### Agenda 

- Next Release: remaining issues
- OSGeo AGM submission

### Next Meeting
September 17th, 2021

***
### Next Release: remaining issues

Jim noted 2 remaining PRs that need finishing up:

- [PR 677 - Editing Tools](https://github.com/geomoose/gm3/pull/677), looks nice, but doesn't quite seem to be finished.
- [PR 678 - pxToLayout units](https://github.com/geomoose/gm3/pull/678) printing scales correctly for non-inch units not producing the correct results yet

On the other hand:
- [Issue 47](https://github.com/geomoose/gm3/issues/47) has been merged as [PR 675](https://github.com/geomoose/gm3/pull/675), setting a new record for the distance between issue # and PR #
- [Issue 670](https://github.com/geomoose/gm3/issues/670) is mostly done, pending the re-org of layer controls PR, Brent has updated the Issue
- [Issue 645](https://github.com/geomoose/gm3/issues/645) regarding ?mapbook= parameter is done. Allowed values are stored in app.js so that arbitrary URLs are not allowed

The original EPIC issue is here for reference:
[https://github.com/geomoose/gm3/issues/670](https://github.com/geomoose/gm3/issues/670)

Jim requests that people who have open issues that have been resolved, please confirm the fixes work and then close the issues.

### Mapbook URL parameter

Brent asked for confirmation on how this solution is supposed to work. Jim gave examples of ?mapbook=default , ?mapbook=test and ?mapbook=editing, as in [https://demo.geomoose.org/3.x/desktop/?mapbook=test](https://demo.geomoose.org/3.x/desktop/?mapbook=test)

These 3 mapbooks (default, test, editing) are the ones currently in the repo. 

- the [default mapbook](https://demo.geomoose.org/3.x/desktop/?mapbook=default) is the regular demo mapbook
- the [ediiting mapbook](https://demo.geomoose.org/3.x/desktop/?mapbook=editing) is currently configured for geoserver, but there are very small differences if a user wants to use TinyOWS.
- the [test mapbook](https://demo.geomoose.org/3.x/desktop/?mapbook=test) is intended to hold all the examples of different service types

The editing mapbook references local host for the server that hosts the editable layers (e.g. a geoserver on localhost), currently the live GM version does not have a geoserver set up, but users can test it locally if they have a server to test against

### Documentation

Brent will add a PR for the editing doc he's got.  

Brent also mentions that we need a doc on how to contribute to [the GeoMoose docs](https://github.com/geomoose/gm3/tree/main/docs). Something similar to the clarity of the [Mapserver doc for docs](https://mapserver.org/development/documentation.html) would be great.

### OSGeo AGM submission




