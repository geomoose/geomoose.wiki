## GeoMoose PSC, August 20th, 2021

### Location
https://web.libera.chat/?channels=#geomoose

### Attending
BrentFraser, jmckenna, klassenjs, EliL, blammo, tchaddad

### Agenda 

- Next Release: remaining issues
  * [Issues and PRs](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-08-20#next-release)
  * [Editing servers](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-08-20#editing-servers)
  * [Multiple Mapbooks](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-08-20#multiple-mapbooks)
- OSGeo AGM Video and Slides submission
  * [2020-2021 accomplishments](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-08-20#2020-2021-accomplishments)
  * [video champion](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-08-20#video-champion)

### Next Meeting
September 17th, 2021

***
### Next Release

Jim noted 2 remaining PRs that need finishing up:

- [PR 677 - Editing Tools](https://github.com/geomoose/gm3/pull/677), looks nice, but doesn't quite seem to be finished.
- [PR 678 - pxToLayout units](https://github.com/geomoose/gm3/pull/678) printing scales correctly for non-inch units not producing the correct results yet
- We need to stand up an editing server for the editing demo to work against

On the other hand:
- [Issue 47](https://github.com/geomoose/gm3/issues/47) has been merged as [PR 675](https://github.com/geomoose/gm3/pull/675), setting a new record for the distance between issue # and PR #
- [Issue 645](https://github.com/geomoose/gm3/issues/645) regarding ?mapbook= parameter is done. Allowed values are stored in app.js so no passing of arbitrary URLs
- [Issue 670](https://github.com/geomoose/gm3/issues/670) is mostly done, pending the re-org of layer controls PR, Brent has updated the Issue

The original EPIC issue is here for reference:
[https://github.com/geomoose/gm3/issues/670](https://github.com/geomoose/gm3/issues/670)

Jim requests that people who have open issues that have been resolved, please confirm the fixes work and then close the issues. Heearing this, Brent closes:

- [Issue 631](Issue 645](https://github.com/geomoose/gm3/issues/631)
- [Issue 636](Issue 645](https://github.com/geomoose/gm3/issues/636)

### Editing Servers

- GeoServer: The plan is to have a Geoserver instance that the main editing demo will work against. Jim can set this up.
- TinyOWS: for people interested in TinyOWS implementation, Jeff will have a TinyOWS MapServer demo on [ms4w.dev](https://ms4w.dev/)

### Multiple Mapbooks

Brent asked for confirmation on how this solution is supposed to work. Jim gave examples of ?mapbook=default , ?mapbook=test and ?mapbook=editing, as in [https://demo.geomoose.org/3.x/desktop/?mapbook=test](https://demo.geomoose.org/3.x/desktop/?mapbook=test)

These 3 mapbooks (default, test, editing) are the ones currently in the repo. 

- the [default mapbook](https://demo.geomoose.org/3.x/desktop/?mapbook=default) is the regular demo mapbook
- the [ediiting mapbook](https://demo.geomoose.org/3.x/desktop/?mapbook=editing) is currently configured for geoserver, but there are very small differences if a user wants to use TinyOWS.
- the [test mapbook](https://demo.geomoose.org/3.x/desktop/?mapbook=test) is intended to hold all the examples of different service types

The editing mapbook references local host for the server that hosts the editable layers (e.g. a geoserver on localhost), currently the live GM version does not have a geoserver set up, but users can test it locally if they have a server to test against

### Documentation

Brent will add a PR for the editing documentation he has put together.  

Brent also mentions that we need a doc on how to contribute to [the GeoMoose docs](https://github.com/geomoose/gm3/tree/main/docs). Something similar to the clarity of the [Mapserver doc for docs](https://mapserver.org/development/documentation.html) would be great.

### OSGeo AGM Video and Slides submission

Apparently OSGeo projects are supposed to submit a 1 minute video by August 30th for the AGM in October. Projects were sent a submission URL, so we will have to find ours if we want to meet the deadline. 

The detail and timeline for Video is as follows:
- Needs to cover 2020-2021 at minimum (period since last AGM), can include som 2019 if necessary
- Submit by Aug 30, (Bob has the submission URL?) then 
- Video goes live on September 10th, in time for FOSS4G attendees to see it ahead of the meeting at the conference
- AGM is late October, and slides will also be presented there

### 2020-2021 Accomplishments

Jim notes that for 2020-2021, the GeoMoose project released 3.7.0, and mad a major push on the whole editing thing. However editing isn't in an official release yet. **It would be nice to cut a 3.8.0 before the video/slides need to be submitted**. _Maybe even knowing a 3.8.1 will be needed_. Brent is ok with merging the on-map editing controls as is, and we can always move the two comments to a new issue, so this seems like a realistic possibility.

Eli notes that thanks to several community contributions, another big accomplishment for 2020-2021 is that GeoMoose now supports many more languages.

### Video champion

GeoMoose is Slide #50 in this slideshow that needs to be updated: [https://docs.google.com/presentation/d/1brbBb7-sKRI6U4dZ7LKnBT_-NnWzyS2TaZqVXzy8RDo/edit#slide=id.g1](https://docs.google.com/presentation/d/1brbBb7-sKRI6U4dZ7LKnBT_-NnWzyS2TaZqVXzy8RDo/edit#slide=id.g1)

Blammo is prepared to gather all the materials and update slides, but we need to write a blurb that can be read highlighting all the awesomeness we want to communicate, and it would be good if a spokesperson / narrator for the video can step forward. Send send any ideas for video content, or even video snippets to Bob.