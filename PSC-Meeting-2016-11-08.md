* **Time**: 8th of November 2016 at [19.00 UTC](http://www.timeanddate.com/worldclock/fixedtime.html?year=2016&month=11&day=08&hour=19&min=0&sec=0%2016.00UTC)
* **Location**: #geomoose channel on irc.freenode.net (connect directly in your browser via [webchat](https://webchat.freenode.net/?channels=geomoose))
* **Agenda**
  * roll call
  * GeoMoose 3.0. Plans, funding, and progress.
  * FOSS4G 2017 in Boston
    * Who's going?
    * Any interest in coordinating a code sprint? Workshop? 
  * Set next PSC meeting date

* **Summary**
  * Attending:
    * theduckylittle, jklassen, jmckenna, BrianF, EliL, blammo, BrianF, tchaddad
  * Sends regrets: N/A
  * Discussion

  **GeoMoose 3.0. Plans, funding, and progress**

  Some great progress made since the April meeting. Over the summer there was work done to take the 3.0 goals from the April planning meeting to put together a real proposal Focusing on exercising WxS and moving an increasing amount of logic into Javascript. theduckylittle started moving forward on modernizing the stack and getting a kick start on 3.0 development, and there is reason to believe that there will be a beta by the end of the year.

  The 3.0 version will be built on the following tools:
    * npm and grunt to handle managing javascript dependencies and task running
    * Webpack and Babel to enable the use of JSX and ES6
    * React and Redux to do state management
    * OpenLayers 3 for Mapping

  There will also be a style guide, and documentation on how to use pull requests and set up a dev environment on Windows. The new repository does not have any dependencies on sub-modules or any tools that don't work on Windows. 

  Check out the GM3 github repo for a peek at what's coming: https://github.com/geomoose/gm3

  **Funding tidbits**

  Figuring out funding pathways for users is an ongoing goal. One option is to use a 501c3 to collect donations to fund specific work on features or new development. SharedGeo is well positioned to play this role, but there needs to be a little follow up. Looking at the QGIS model and adapting for the GM situation is one idea.

  **FOSS4G 2017 in Boston**

  Several PSC members look to be able to be in Boston: theduckylittle, jklassen, EliL, BrianF, tchaddad. 
We would expect to be at a 3.0 or 3.1 at the time of FOSS4G Boston, so would like to plan to have one or more of a BOF, PSC meeting, sprint or even a workshop, if possible.  

  **Action Items**
    * Contact sharedgeo and look to setup Donation buttons for GM
    * theduckylittle will submit a 3.0 abstract to FOSS4G
    * theduckylittle and Brian will collaborate on a possible Workshop for FOSS4G Boston

  **Next meeting**

  Sometime in early February there will be a doodling of dates.