PSC Meeting 2026-05-29

https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-04-17](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-04-17)

### Attending
jmckenna, tchaddad, chughes, theduckylittle, jimk

## Agenda

* Check-in on GeoParquet
* Housekeeping on PSC list / calendar
* Move next meeting to June 26th? - this meeting was moved back two weeks and next meeting was moved up a week
* others


***
### Check-in on GeoParquet

jimk is working on stress testing the GeoParquet Code, and also mentions that there is a pull release related to COG (https://github.com/geomoose/gm3/pull/986). Chris has not yet had time for testing due to other ongoing server updates. tchaddad same. 

theduckylittle mentions that he did write up the instructions on how to generate the GeoParquet, that is now in the data repo. Also of note: GitHub pages, et al, do not seem to allow "Range" requests. Without that GeoParquet is difficult. The google bucket will be the best way to serve it for now, unless there is an open source alternative location where we can host it from. jimk mentions that demo.geomoose.org is available for serving files, it is apache, but can handle range requests.

As seen here: https://github.com/geomoose/gm3-demo-data/tree/main/demo/parcels - the parquet file and the creation instructions

jimk would like to improve the geoparquet generation in the conversion notes. he has some direct GDAL commands in the PR comments that have been tested, and https://www.geomermaids.com/cookbook/geoparquet/ has a more complete DuckDB formula.

### Next Meeting
June 12, 2026