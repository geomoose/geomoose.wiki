PSC Meeting 2026-12-14

https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-10-16](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-10-16)

### Attending


## Agenda

* Review development process
  - I don't want our development process to get bogged down with PSC review of all PRs and go towards tedious.  
  - We have this, https://www.geomoose.org/rfc/rfc-4.html#git-commit-practices, and fairly clear (and similar to industry practices) of PRs and merges.  
  - Some PRs are worth PSC discussion so not blanket against this, just think it is worth discussion.
* PR Discussion
  - 1042 - Replace Turf with QDGEO
  - 1046 - More testing
  - 1061 - How-To update for basemap toggle
  - Various Chores
  - 1057 - How-To favorites config (new contributor)
  - 1058 - Config to remove no scaleline option from print (new contributor)
  - 1066 - add search to mobile
* Outstanding Issues
  - 1055 - legend refresh (main one that annoys Chris)
* Make 2027 budget request?  
  - Review 2026 spending
  - Need to complete 2026 annual report
  - I haven't seen or heard a call for this but typically, this time of year we would do this.  
  - Similar to previous years might look like this, https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2023-12-08 although it seems code sprint funds don't come through the annual budget process so we might want to do that separately.  
* item 4 
* Other agenda items welcome.

* Topics lingering
    * LLM Policy 
    * Other?

***
### Replace Turf with QDGEO
* A lot of discussion about introducing a new dependency that used AI (QDGEO built by duck with code assistance from Codex and Claude Code).
    * Main concerns with AI usage were disclosure, and that there be someone who has reviewed and understood the code.
    * Other concerns were regarding using AI dependencies that have little community or project stability, or if OSGeo chooses a no-AI usage policy.
* QDGEO is smaller, faster, and more correct
* Main issue with current state is a GeoMoose bug, not a QDGEO bug (large negative buffers - QDGEO returns an empty geometry, Turf would create a geometry, allowing GeoMoose to move forward)

### Quick Budget Discussion
* Very brief discussion about 2026 budget report/2027 request
* Nothing seemed to be time critical, discussion about completing the annual report by the end of the year if needed, no 2027 budget page yet

### item 3
xyz
