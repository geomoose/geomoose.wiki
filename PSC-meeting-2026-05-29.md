PSC Meeting 2026-05-29

https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-04-17](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-04-17)

### Attending
jmckenna, tchaddad, chughes, theduckylittle, jimk

## Agenda

* Check-in on GeoParquet
* PR for COG support
* June Meeting Moved Again
* Topics for next month


***
### Check-in on GeoParquet

jimk is working on stress testing the GeoParquet Code, Chris has not yet had time for testing due to other ongoing server updates. tchaddad same. 

The two "bugs" found so far are: 
1) search treats a null column as matching everything and 
2) the geometry column name detection doesn't appear to work as intended.

It looks like these issues might be related to api change in Hyparquet when it finds geometry and automatically returns some stuff (per hyparquet docs):

`If Hyparquet detects a GeoParquet file, any geospatial column will be marked with the GEOMETRY or GEOGRAPHY logical type and decoded to GeoJSON geometries. Set the geoparquet option to false to disable this behaviour.` 

theduckylittle will work on fixing these now...

theduckylittle also mentions that he did write up the instructions on how to generate the GeoParquet, that is now in the data repo. 

As seen here: https://github.com/geomoose/gm3-demo-data/tree/main/demo/parcels - the parquet file and the creation instructions

One related issue is that GitHub pages, et al, do not seem to allow "Range" requests. Without that GeoParquet is difficult. The google bucket will be the best way to serve the demo Geoparquet file for now, unless there is an open source alternative location where we can host it from. jimk mentions that demo.geomoose.org is available for serving files, it is apache, but can handle range requests.

jimk would like to improve the geoparquet generation in the conversion notes. he has some direct GDAL commands in the PR comments that have been tested, and https://www.geomermaids.com/cookbook/geoparquet/ has a more complete DuckDB formula. chris agrees that "How to create geoparquet" documentation would be useful if specific things need to be done for it to work in geomoose (like specific geometry columns)

### PR for COG support

There is a pull release related to COG (https://github.com/geomoose/gm3/pull/986). This is essentially getting COGs to work directly in geomoose, without needing MapServer or any other server in the mix. This required an update from OpenLayer 6 to 10, which is good and something we want to do anyway, but is on the cusp of causing breaking changes.

The COGs appear to work very well now (!), with the various compression options at data types supported. There might be a restriction that they have to be 3857 for now. It would be nice if we could implement some of the rescaling for float or color ramps or hillshade type stuff eventually, but that isn't necessarily COG specific, nor a small amount of work. 

One issue related to upgrading to OpenLayers 10 is that the USNG grid layer is no longer compatible with OL10, so we should check around on if this is a problem for folks - maybe a post to the listserv? the duckylittle remembers that it was a SharedGeo-sponsored feature that may have been required for a spec project. 

Update: Duck updated the USNG collar to work with OL10.

### June Meeting Moved Again

May meeting was moved back two weeks and June meeting was already moved up a week, need to fix, so:

WAS June 19, then June 12, BUT NOW the **new date is June 26th, 2026** - see you all there!

### Topics for next month

- Keyboard Navigation
- LLM Policy