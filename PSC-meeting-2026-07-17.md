PSC Meeting 2026-05-29

https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-05-29](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-05-29)

### Attending
tchaddad, jmckenna, chughes, theduckylittle, jimk

## Agenda

* Status of various PRs and potential release
    * Check-in on GeoParquet
    * Print
    * Annotations & Measurements (merged)
    * COGs (merged)
    * Others
* Topics lingering from May meeting
    * Keyboard Navigation
    * LLM Policy

***
### Status of various PRs and potential release

#### Check-in on GeoParquet

feels like this enhancement is "done enough" for the current funding available... can obviously extend in future enhancement rounds. chughes mentions some speed issues, and asks about possible access restrictions on parquet files. if data is passed to the browser a user can intercept this, regardless of restrictions, but access could be limited to internal users only. This isn't a new issue introduced by Parquet, rather any service serving features would have the same issue (e.g. WFS). 

#### Print 
[Print to scale](https://github.com/geomoose/gm3/pull/999), and [scale line enhancements](https://github.com/geomoose/gm3/pull/1000) are both waiting to be finalized. duck would love some feedback on the default scale to deliver for Print to Scale. The 1:50 scale was asked for by the sponsor of the work. Apparently that's a big one for FEMA maps.

#### Annotations & Measurements (merged)
#### COGs (merged)
### Others ?

### Topics lingering from May meeting

- Keyboard Navigation
- LLM Policy