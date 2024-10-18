https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2024-09-20](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2024-09-20)

### Attending
tchaddad, jmckenna, EliL, and jimk (via matrix)

## Agenda 

* This is the last PSC meeting before the November Sprint, so the agenda is to fully fill in the Sprint details on the Sprint wiki page so that those planning to attend know what they can expect. That wiki page is here: 
https://github.com/geomoose/geomoose/wiki/2024-GM-Sprint 

***
### Sprint - finalizing of details

The evolving wiki page is here:
https://github.com/geomoose/geomoose/wiki/2024-GM-Sprint

#### documentation improvements
* there have been a few doc related issues captured in GitHub over the past few years, and they really should make it into the real Docs I think

#### issue tracker
* review of outstanding bugs / issues to see how high priority they might be for fixing in 3.x

#### GM 4.0 and library changes.  
* Those can have big direction implication.  
* one of the bigger things is figuring out what a GeoMoose 4 would look like
* the 4.0 discussion is really a big fork in the road in terms of support - we have to continue to do a great job on 3.x until 4.x exists and is a viable thing for people to use


#### GM niche and use cases (this agenda 2x: 3.x and 4.0+)
* a changing landscape of many municipal GIS programs doing away with servers?  
* It seems to be a trend that more governments are doing away with any physical or rented servers in favor of all hosted/cloud solutions.  
* I think the supporting serverless and having some sort of more user friendly site builder tool are likely in for GM4.
* A hosting/consulting/cloud option for and around GM could also be useful for agencies that don't want servers
* lots of GM downloads/installs this month with new MS4W: 300+ so far

#### More demos/examples
* Editing app (WFS-T?)
* mobile (jquery mobile EOL?
* mobile with bigger screen (tablets, include search, etc)
* mobile location from sensor, not ISP
* Embedding GM into another page (with or without control)

#### authentication
* access restricted data
* browser and W*S authentication
* related to editing?
* The thing GeoMoose can’t do is handle an OpenID type redirect as an auth challenge because it expects an image or GML, not random HTML as a response for a map source
* Jim has GM on authenticated sites. It tends to work best if the same auth that gets to the GM index.html also authorizes the map sources
* Yeah, with the layer authentication use case, the one that comes up is a mixed environment where one or more layers may be on an ESRI server. I know some users that may be in that situation. They want to continue to use GeoMoose internally for internal staff, but store a few things in ArcGIS online
* AGOL auth can be messy.  If they are logged into AGOL first, it might work
* Some auth is probably solvable, some isn't
* MapServer level?  Source yes, proxy messy?
* New MapServer 8 conf and Feautre API coming too


