PSC Meeting 2026-09-18

https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-08-21](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2026-08-21)

### Attending
EliL, chughes, tchaddad, jimk, jmckenna

## Agenda

* Status of various PRs continued...
    * Please review the open PRs ahead of meeting if possible
    * [List of open PRs is here](https://github.com/geomoose/gm3/pulls)

* Topics lingering
    * LLM Policy
    * Other?

***
### Status of various PRs continued...

Here are some preparatory notes on the 9 primary open PRs to move us along. 

First a list with links:
- [938](https://github.com/geomoose/gm3/pull/938) Feature: Adding GeoParquet Support
- [975](https://github.com/geomoose/gm3/pull/975) Added keyboard navigation to map (DRAFT)
- [1013](https://github.com/geomoose/gm3/pull/1013) Feature: Feature Report! 
- [1015](https://github.com/geomoose/gm3/pull/1015) Feature: Promote the basemap toggle
- [1018](https://github.com/geomoose/gm3/pull/1018) Fix: Defer projection definition for faster load times
- [1019](https://github.com/geomoose/gm3/pull/1019) Fix: Print image canvas with no matrix transform
- [1021](https://github.com/geomoose/gm3/pull/1021) Fix: Only print the scale label when the map rendered at that scale
- [1029](https://github.com/geomoose/gm3/pull/1029) Fix: Default to blank image on tile error load
- [1031](https://github.com/geomoose/gm3/pull/1031) Feature: Add template handling for "." properties

Next steps?

From a cursory review of the comments / tests, it would seem that 4 items: 938, 1013, 1021, 1031, are ready to merge. 2 more items: 1018 and 1019 both seem uncontroversial.

3 PRs are not yet ready:
- 975 remains a draft
- 1015 had a lot of discussion, and seems very very close to ready (subject to final comments or requests for further changes)
- 1029 seems to have lingering issues, per chughes last comment

All other open PRs from 2026 are maintenance bumps that likely don't require discussion.

#### Decisions

- [938](https://github.com/geomoose/gm3/pull/938) GeoParquet **good to merge** (as is for now, more improvements likely after the fact)
- [1013](https://github.com/geomoose/gm3/pull/1013) Feature Report is **good to merge**
- [1021](https://github.com/geomoose/gm3/pull/1021) Scale labels **good to merge**
- [1031](https://github.com/geomoose/gm3/pull/1031) Dot properties **good to merge**
- [1018](https://github.com/geomoose/gm3/pull/1018) Defer Projections **good to merge** test more when in place
- [1019](https://github.com/geomoose/gm3/pull/1019) Print Canvas with no Matrix transform **good to merge** test more when in place
- [1029](https://github.com/geomoose/gm3/pull/1029) **CANNOT YET MERGE** other issues uncovered need to be documented as related issues
- [1015](https://github.com/geomoose/gm3/pull/1015) **CANNOT YET MERGE** duck made additional changes and should be tested again to test things like interactions with the Visible tab, and any other negative effects (such as non-exclusive names for basemap toggle Map Sources causing issues) 


### Topics lingering

We didn't get to lingering topics as we had a lot of PRs to discuss!