https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2022-02-18

### Attending
Dan, Brent, tchaddad, klassenjs, jmckenna, ..

### Agenda

* closing tickets and last call for 3.8.1 or 3.9
* Development priorities - "big rocks" that do not necessarily push towards a new version.
* Direction setting - future vision, what might a "4.0" look like. 

***
## Last call for 3.9

* Jim suggests that the "limit number of features buffered PR" AKA "Adjustable Buffer Count" implies we should call the next release 3.9, and no one has objections to that. See the PR for more info: https://github.com/geomoose/gm3/pull/715
* general agreement that a change like the above will need docs and/or examples for how to configure
* Singularity bug may be back - this could now be something that can be user configured, so we will try to confirm and open a new ticket for it

## Priorities

* we should issue a clean 3.9 at least before considering a next major release, and in general should be more regularly dropping the patch releases.

* Duck mentioned that we have a pile of High level audit warnings right now that we would like to get fixed buuut it'll require an upgrade to Webpack 5 which we are not ready for. Seems like we are close on that.

* also need the configuration doc update for the 3.9 release

## Direction Setting

* As a bit of a transition point, duck mentions that klassenjs has the position that we "Have a big library" which we sorta do. But in the wild it feels like no one has taken the library and run with it. So do we keep apps and library separate?
* Jim still thinks there is value in having the apps and library separate
* Brent thinks we need to document some kind of a GeoMoose  API, to encourage use of the GeoMoose library
* Duck thinks this is a fair point: we used to have some sort of automated API generation
