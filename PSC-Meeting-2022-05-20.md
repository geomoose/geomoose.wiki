https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-04-15

### Attending
theduckylittle, blammo, EliL, jmckenna, tchaddad, klassenjs

### Agenda

* open issue priorities
* continued discussion of SharedGeo funds use
* continued future directions brainstorming
* etc

***
### Calendar review 2022 dates

Please review the remaining 2022 meeting dates and advise on any changes or milestones we should be planning for: https://github.com/geomoose/geomoose/wiki/PSC-Meetings

## Open issue priorities

New issues reported recently:
- https://github.com/geomoose/gm3/issues/727
- https://github.com/geomoose/gm3/issues/728
- https://github.com/geomoose/gm3/issues/730

@theduckylittle says that for 727, he's +1 on adding a warning that things should be in 4326 because maintaining a full EPSG library and doing all the reprojection is... difficult at best, impossible at the most cynical, and doing "automatic reprojection" leaves people unsatisfied. 

Also, 728 seems like an easy and practical thing to add.

For 730: duck is also willing to (Re)attack the consistency among service offerings once we fix/simplify the filter structure. Most of the issues are related problems but stuffing in new operation/calls/translators to the different servers and then changing the filter structure will make more work doing the former.

## SharedGeo funds discussion

The two big ideas out there are 

1. Major version house-keeping, 
2. Using it as bootstrap money to bring in a designer

### Discussion on Option 1:

Major version house-keeping seems to be a perpetual need so EliL always thinks it is a good idea with unrestricted funds. Duck mentions that this janitorial task is fairly obvious but would require a pile of time from him and Jim. Particularly Jim for his testing acumen. EliL has much respect for klassenj's testing skills: "rivals me for random button combinations that do weird things, true testing accumen!"

We didn't get to an action item here, possibly due to lack of time / focus. Safe to say it is still a big need, always there. 

### Discussion on Option 2:

See an initial discussion on the designer option on the mailing list here: https://lists.osgeo.org/pipermail/geomoose-psc/2022-April/000965.html

More info on the designer ask:  A better "Walk up" experience so to speak, the goal is a cleaner UI

* screens that mock up what the catalog should look like, 
* how the  grid should present itself, and how the map should interact. 
* Bonus would be a: Cohesive font and color palette. That makes it way into the map as well. 

klassenjs mentions that his only concern with a designer is that things stay flexible and aren't oversimplified.  Simplified is good, cleaner is good, as long as the more complex stuff is still possible.

tchaddad mentions some examples of applying a custom color scheme would be great (as someone who always needs to turn everything blue for ocean related work)

EliL (paraphrasing) suggests (paraphrasing) we branch out and name our color schemes "GeoMoose, GeoElk, GeoWhale,...."

Action item would be to continue brainstorming the designer idea as a wiki page that could become the work plan?

Ducky points out that for us to go this route  RFC-1 would say that is a list-based vote item. So we will want to create an RFC and then once the details are recorded and agreed, we can vote on the RFC via the mailing list.

## More on Future directions



