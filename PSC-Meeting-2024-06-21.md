https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2023-05-17](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2024-05-17)

### Attending
BrentFraser, jmckenna, klassenjs, tchaddad

## Agenda 

* Sprint Planning: Dates, Venue, etc
* Sprint Planning: Agenda Ideas


***
### Sprint Planning: Dates, Venue, etc

We reviewed who might be thinking of going to the FOSS4GNA 2024 event in September. Roll call was as follows:
- @theduckylittle - was not present at this meeting, but indicated previously on the list that he has a talk accepted
- @klassenjs - maybe, will be easier to get costs covered if presenting, and still time to submit before June 30th deadline
- @BrentFraser - no
- @jmckenna - not sure, most likely not?
- @tchaddad - working on yes

For those interested in tracking it, the evolving [schedule for the FOSS4GNA 2024 meeting is available on Whova](https://whova.com/embedded/event/yES4SgdEKaaEK0AD6y4YnM1DD3NRWjkPECkzqJQHhCY%3D/)

### Sprint Planning: Agenda Ideas

We had a good discussion last month - main topics recorded last month were as follows:
-    What can we identify as the most common use cases? What workflows do we want to target?
-    What corner cases did we solve that made GM3 more difficult to use than GM2?
-    What does IT life look like for a GIS manager today?
-    How to better engage / grow community around the project, Are there any other communication tools that would attract more users, more feedback?
-    Exploring new prototypes, formats, workflows and site builder ideas to lower barriers to entry
-    Should we evolve / market around a GM-frontend and GM-backend approach?

The primary new item discussed in June was additional interest in [GeoParquet](https://geoparquet.org/) 

@jmckenna noted that based on reading a GeoParquet release news item.....it's sure a big buzz format now...something related to GeoParquet + GeoMoose could be a good additional topic: see [https://github.com/opengeospatial/geoparquet/releases/tag/v1.1.0](https://github.com/opengeospatial/geoparquet/releases/tag/v1.1.0) for more details

@klassenjs noted that we did some testing of loading silly big geoparquet files into OpenLayers to see if it makes sense to support it in GeoMoose. The general feeling was yes, but with some more thought needed about tooling. The big issue was (at least how we were testing it), the whole file needed to be loaded into the browser.  So there was definitely a line where the single file simplicity advantage of parquet was lost over the not having to load the whole dataset advantage of something like MVT. But even at that, it was still responsive with a surprisingly large dataset (7 county twin cites area parcel dataset). Also geoparquet supposedly supports multiple layers/datasets in one file, but I don't think the OGR writer I was using supported that.

@tchaddad shared that there was an interesting talk about geoparquet at the [FOSS4GNA in 2023](https://2023.foss4gna.org/schedule.html#schedule), which doesn't seem to have been recorded, but which seems to be available from a different conference here: [https://www.youtube.com/watch?v=PFWjMHXdRdY](https://www.youtube.com/watch?v=PFWjMHXdRdY) The specifics of how the format is loaded into the browser in this example was using: [https://github.com/kylebarron/parquet-wasm](https://github.com/kylebarron/parquet-wasm)

Meeting adjourned 11:46 am Pacific time.