https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2023-06-16


### Attending
klassenjs, jmckenna, tchaddad, theduckylittle

### Regrets
EliL

### Agenda

* Security item
* Unit Tests
* Potential Experimental branch
* Future planning
* Action Items


***

https://web.libera.chat/?channels=#geomoose

### Security item
jmckenna alerted everyone to a [Security release of libwebp](https://www.mozilla.org/en-US/security/advisories/mfsa2023-40/). Some discussion on how this could imapct users. Seems like the most likely path would be webp formatted tile caches, which could become a more common format over time (see [this example talk from FOSS4G Kosovo](https://www.youtube.com/watch?v=1hiPoTFn1CA).)

### Unit Tests
@theduckylittle would like to scrub up the entire WFS stack to be cleaner and make sure that we have reprojection tests in place. We think we have enough in @BrentFraser's tests for this, but duck has also been thinking about taking that Mapbook and using it to feed some automated tests. Or, barring that, bringing in https://playwright.dev/ to do some headless testing *just for this*. Playwright works with Javascript based tests, so we can write jest-style tests but with screen shot support. Playwright tests might also help with the recently bumped bug for the virtual table causing "twitches" when columns/data get quirky. Though, to be honest, we may have issues making that behave consistently under all situations without forcing the admin to spec a row/cell size.

### Potential experimental branch
@theduckylittle has been working on [this interesting project](https://github.com/planetlabs/maps) which aims to provide a mapping between React's declarative components and OpenLayers' imperative API. An example of what how this could be used [can be found here](https://github.com/planetlabs/maps/blob/main/site/src/components/examples/Basic.jsx). @theduckylittle will be presenting on it at the upcoming FOSS4GNA. If GM moved in this direction, the changes would obviously require a 4.0 version, as it would break some backwards compatible promises. 

### Future planning
Before an experimental 4.x becomes a real thing, @theduckylittle would like to make the 3.x branch as bug-free as possible. 

There are a random grab bag of items currently in the 4.x milestone that would need to be revisited, as well as several 3.12 milestones that need to be pushed to 3.13 or beyond. @klassenjs has now created a 3.x Future milestone to capture the former 4.x items. @theduckylittle would like to start over from the `main` branch on WFS issues, and re-inventory how we've done the projection work as one of the major work areas to round out 3.x, in addition to having the issue owners review all outstanding issues for continued relevance / closure so that we can have as clean a slate as possible.

### Action Items
- Everyone should review their open Github issues and close the ones that are closeable or no longer relevant
- @tchaddad also needs to follow up on resolving Zenodo DOI updates for new releases

Meeting adjourned @ 12:05pm Pacific, see you all Friday October 20th.
