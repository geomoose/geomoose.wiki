https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: [https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2025-03-28](https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2025-03-28)

### Attending
tchaddad, jimk, chughes, elil, theduckylittle, jmckenna

## Agenda
* Meeting WCAG Accessibility standards
  * I'd like to talk a bit about how GeoMoose 4 (and ideally 3) could be adjusted to meet WCAG 2.1 Level AA, as all state and local governments will need to meet that standard for all public web content - A lot of it will be up to the admins on how they configure their GeoMoose sites, but some of it (like keyboard navigation) has more to do with GeoMoose itself than how it's configured - Chris
* GM4 continued
***

### Meeting WCAG Accessibility standards 
Chris recently learned a lot about WCAG 2.1 Level AA accessibility for web content and pending requirements.  There are a lot of options/possibility. Duck seems to have previous experience with this too.  

Why this is important: https://www.ada.gov/resources/2024-03-08-web-rule/

1. In the (interactive) map realm this is sort of new
2. How is this related to Section 508 compliance? (similar but one is local and one is federal)
3. An incremental and practical approach seems good
4. Early focus would be interface navigation, map navigation, more
5. An example (see arrow keys for navigation), https://gis.oregonmetro.gov/metromap/ and https://gis.oregonmetro.gov/metromap/about?section=accessibility
6. Chris will open issue(s) for some of these
7. Chris also has a starting inventory of where we stand now.  
8. Testing tool, https://accessibilityinsights.io/docs/web/overview/
9. useful link about keyboard navigation: https://accessibleweb.com/question-answer/navigate-website-keyboard/
10. background link on WACG 2.1: https://www.w3.org/TR/WCAG21/

Local Governments are a key audience of GeoMoose historically, and these users will be required to be WACG compliant by April 2026, so we should have this as an improvement area for GM3/GM4 over the coming year.

### GM4 continued
Of course accessibility can be a major effort.  Revisiting MapServer dependency comment from the last meeting caused confusion.  

