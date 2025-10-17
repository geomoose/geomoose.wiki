# Geomoose 3.15 as a bridge to 4.0
We've got some flexible spending cash from SharedGeo that we would like to use to sponsor some development for 3.15 which would be our "tween" version:

- Supports GeoParquet for vector layers 1:1 with WFS
- Supports streaming GeoTIFF layers
- Update interim style definitions
- Both of the above would include the performance enhancements from the gm4 demo.

SharedGeo has asked that the PSC approve this as an expenditure.

The PSC discussed this and are generally in favor, with some clarity needed on expected budget proposed, initial features covered, and timeframe for the work. Next steps would be to fill in some of the following information:

`The proposed "not to exceed amount" is $ ______ , for the purposes of adding the specified functionality _________ (insert bullets here) to a GM 3.15 in the next ______ (time period to be specified).`

## Comments / Discussion to date

- **Question:** can the GeoParquet option respect the relevant bounding box instead of responding with the whole file? Using internal row grouping/sorting within the GeoParquet file? 
   - **Response:** Geoparquet isn’t necessarily partitioned geographically … so feature requests aren’t necessarily bounding restricted.
- **Question:** can GeoParquet be in something other than 3857/4326?
- others?

### Follow-up
This wiki page to be updated as questions arise and are clarified...