
## GeoMoose PSC, February 5th, 2021

## Attending
Duck, Jim, Brent, Eli, Jeff, Tanya

## Agenda 
in rough order:

- Travis update
- Editing update
- Budget 2021
- Next release(s)
- Translations
- GitHub updates

## Next Meeting
Early to Mid-April, 2021
***

### Travis

Looks like we can do what we will need with GitHub Actions. We don't do a lot of complex CI, don't make any outbound API calls, basically we just load up the app, build it, and run the fairly basic tests. Looks very similar to what GitLab has, and there exists a lot of Node support there. We mainly want something that can return a Go/No-Go reliably based on npm test. One thing that is still unclear is We _may_ have to skip some of the OL integration tests depending on whether we can install the NPM canvas module. Duck is going to delve deep to figure out what is possible.

### Editing

Progress is at about 70%. BrentFraser has been doing testing and brought some sponsorship money in to get the feature out the door. Right now it is possible to create new features, edit properties, and update geometries. Over the next 3-4 weeks we will be able to finish up the features list and get some polish on it. There will need to be some new docs updated for the features and also some old documentation updated to account for some UX changes that will be coming along with the update.

Suggestion that we use the next PSC meeting (6-8 weeks from now) to prep for a demo, and then deliver a demo at TCMUG, so that it can be recorded and linked to.

Another goal is to work towards a  "workshop" style slide stack, that can be used to present from

Currently the demo will be based on using it with GeoServer, but there is also work on getting it running with TinyOWS.

### Budget 2021

Currently we have the default OSGeo of $500, and have not made a specific additional request. 

- See: https://wiki.osgeo.org/wiki/OSGeo_Budget_2021
- more info on the OSGeo list here: https://lists.osgeo.org/pipermail/board/2021-January/012866.html

It is unclear if we have missed the opportunity to make a request for additional funds, so Eli and Tanya will try to follow up and find out the status, and also will get the dates for the fall window where a request for 2022 should be submitted. An early plan will help use react more quickly at the next opportunity.

### Release

Looks like we will be doing a short term release that bundles fixes from the fall that are already in master, followed by a major release in a couple of months, or whenever editing becomes available.

- minor release will contain: Some translations, an extent bugfix, possibly the DDG Privacy extension fix, and a few other small items
- major release will contain: editing!

### GitHub switch from 'master' to 'main'

This has been on the TODO list since the option came available, but has not yet been acted on. Thanks to Jim who made it happen during the meeting. All active repos have now been updated, and all inactive repos have now been archived.

### Translations

After a little outreach by Eli we got several contributions of translations, which is great. Having translators add themselves to AUTHORS and make a PR seems to be working.

### Next PSC meeting

Approx 6-8 eight weeks from today so early to mid April. The next one will be via Jitsi so we can discuss the plan for a demo of editing features, most likely at a T.