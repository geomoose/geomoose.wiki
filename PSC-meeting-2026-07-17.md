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
    * COGs (merged)
    * Annotations & Measurements (merged)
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

List of possible scale defaults (US Public works use cases):
- **1 inch = 20 feet (1:240)** For detailed intersection layouts, utility alignments, and site-specific public works.
- **1 inch = 40 feet (1:480)** Common standard for residential streets and general utility plans.
- **1 inch = 50 feet (1:600)** Frequently used for grading plans, larger parcels, and overall subdivision layouts.
- **1 inch = 100 feet (1:1200)** City-wide overviews, long linear right-of-way maps, or large-scale utility networks.
- **1 inch = 500 feet (1:6000)** Jim's fire example: common in USNG and fire maps (a 1km square fits on a 8.5x11 sheet).
- **1 inch = 2000 feet (1:24000)** Standard scale for 7.5 minute USGS topo quads

#### COGs (merged)
We will move the COG example to geomoose.org 

#### Annotations & Measurements (merged)
love this improvement!

### Others ?

### Topics lingering from May meeting

- Keyboard Navigation
- LLM Policy