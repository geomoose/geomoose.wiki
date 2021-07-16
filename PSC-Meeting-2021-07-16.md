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

Things have been busy the last few weeks, so we are still chipping away at these tasks, but Brent's priority is to get [#671 mapbook-editing.xml updated](https://github.com/geomoose/gm3/pull/671) merged so that he can move on to documentation and also so that others can try editing. Ducky says he should be able to review that pull request today. Jim is +1 on [#671](https://github.com/geomoose/gm3/pull/671), so a merge should be imminent.

Priorities (in order):
- [#47 Feature Editing](https://github.com/geomoose/gm3/issues/47)
- [#636 Discussion: Re-organization of Layer tools](https://github.com/geomoose/gm3/issues/636) **discussed below...
- [#645 Add a mapbook hash parameter](https://github.com/geomoose/gm3/issues/645)

We also checked in on: [#564 Set Initial Extent by Bounding Box](https://github.com/geomoose/gm3/issues/564) But it looks like this functionality is already available, so this is a docs issue, and Brent will circle back with an example to close the ticket.

> Details on [#564](https://github.com/geomoose/gm3/issues/564) solution:

> There is a `MAP.ZOOM_TO_EXTENT` action in the map reducer. And a matching `mapActions.zoomToExtent` action that even supports projections. This is exposed through the app class (see application.js line 626)

- _**Action Item:** Duck will review and merge [#671](https://github.com/geomoose/gm3/pull/671) asap_
- _**Action Item:** Duck will finalize [#47](https://github.com/geomoose/gm3/issues/47) and [#645](https://github.com/geomoose/gm3/issues/645)_
- _**Action Item:** Brent will move on to finalizing Docs, pending resolution of [#636](https://github.com/geomoose/gm3/issues/636) as discussed below_

#### Edit Tools Layout

There was a discussion about the edit tools layout see [#636](https://github.com/geomoose/gm3/issues/636), and duck clarified that currently:

- The tools on the map represent the current state
- The tools in the catalog get you to that state

The mockups in [#636](https://github.com/geomoose/gm3/issues/636) show which tools are in which set (standard or edit) and what they all look like. There are a lot of icons when both sets are turned on!

More thinking needs to be done as to if both sets will appear in the catalog as in the example screenshot, or if the edit tools instead  appear in the map when that set are triggered. Doing the latter would possibly be a cleaner look, but would also requires more of a re-write, so would take longer.

- _**Action Item:** Brent will create some further mockups that others can agree to, before Duck starts coding on this_

### Next Release

Next PSC meeting is Augst 20th, that seems like a good time to have loose ends tied up, so a release can follow shortly after. This timing allows time for testing, and works for jmckenna with regards to packaging.
