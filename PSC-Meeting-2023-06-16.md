https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2023-05-19


### Attending

tchaddad, Elil, jmckenna, theduckylitte, klassenjs, blammo

### Agenda

* post-Release of 3.11 topics
     1.  https://github.com/geomoose/gm3/issues/835
     2.  Mobile
     3. https://github.com/geomoose/gm3/issues/818
* Measure tool improvements!
   * Open question: How should we handle truncated digits? E.g. if we are given three segment lengths of 1.552, 1.554, 1.554, we display 1.55, 1.55, 1.55. Should the total be 4.65 or 4.66?

* planning for 2nd half of 2023
* GeoMoose slides for the OSGeo AGM? https://docs.google.com/presentation/d/1Ev7RrX_L4fmsRPcu36Z1aMgvoRyLdOpY8dH6Pf4FTxE/edit
* Google Domains transition will effect Geomoose.*
* planning for 2nd half of 2023
* AGM Slides for Local Chapter and GeoMoose.  I edited thema couple of months ago when the call came out, but a couple of things may have changed since then.
* offtopic: is HTTP/2 desirable in our space?
* etc

***

https://web.libera.chat/?channels=#geomoose

### post-Release of 3.11 topics

* Error in the desktop demo: https://github.com/geomoose/gm3/issues/835
* Mobile Demo is currently broken... duck will take a look
* Some request for mobile enhancements - tchaddad will add issues to the tracker
* Elil raises https://github.com/geomoose/gm3/issues/818 for discussion.  theduckylittle: I'm sorta ambivalent. Lazy dev does not want to change the code. Consistency me says "This will require clobbering some events in the life cycle that might make other bugs." UX me says, "I get it.""
Everyone agrees surprises are bad, duck thinks he can see a way forward, will report back...

### Measure tool improvements!

Lincoln county is excited about these. One open question was: How should we handle truncated digits? E.g. if we are given three segment lengths of 1.552, 1.554, 1.554, we display 1.55, 1.55, 1.55. Should the total be 4.65 or 4.66?

the "proper" thing to do with measurements is full precision and round the last one all the while using appropriate units. Everyone seems in agreement on this, so that's where we will go

Other than this, everyone should check the new improvements out - very nice!