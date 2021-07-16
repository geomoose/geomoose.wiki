## GeoMoose PSC, June 18th, 2021

### Location
https://web.libera.chat/?channels=#geomoose

### Attending
BrentFraser, jmckenna, klassenjs, tchaddad, theduckylittle

### Agenda 

- Editing
- Next Release

### Next Meeting
August 20th, 2021

***
### Editing

BrentFraser linked to the Epic issue that contains a summary of what still needs to be done:

https://github.com/geomoose/gm3/issues/670

Things have been busy the last few weeks, so we are still chipping away at these tasks, but Brent's priority is to get [#671 mapbook-editing.xml updated](https://github.com/geomoose/gm3/pull/671) merged so that he can move on to documentation and also so that others can try editing. Ducky says he should be able to review that pull request today so, great. Jim is +1 on [#671](https://github.com/geomoose/gm3/pull/671), so when merged, Brent can move forward.

Next priority is: 
[#636 Discussion: Re-organization of Layer tools](https://github.com/geomoose/gm3/issues/636)
followed by:
[#645 Add a mapbook hash parameter](https://github.com/geomoose/gm3/issues/645)

#### Edit Tools Layout

There was a discussion about the edit tools layout see [#636](https://github.com/geomoose/gm3/issues/636), and duck clarified that currently:

- The tools on the map represent the current state
- The tools in the catalog get you to that state

The mockups in [#636](https://github.com/geomoose/gm3/issues/636) show which tools are in which set (standard or edit) and what they all look like. More thinking needs to be done as to if both sets will appear in the catalog as in the example screenshot, or if the edit tools appear in the map when that set are triggered. Doing the latter would possibly be a cleaner look, but would also requires more of a re-write, so would take longer.

Action Item: Brent will create some further mockups that others can agree to, before Duck starts coding on this


