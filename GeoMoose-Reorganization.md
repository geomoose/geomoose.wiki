========
Overview
========
This document contains the general plan used for the reorganization of the GeoMoose repository upon the switch from Subversion to Git.  There may be differences between the plan and the actual final layout.

====
Plan
====
```
geomoose (The GeoMoose Demo - Top Level Repo.  People should be able to use this as a basis of a new site).
		AUTHORS.rst
		LICENSE
		README.txt (rename to) README.md
		VERSIONS.rst
		Makefile (packaging)
		
		/conf
		/maps

		/docs -> geomoose-docs	
		/js -> geomoose-js
		/services -> geomoose-services

		/site (overrides from /src implemented via build system - later)
			/extensions
			/css
			geomoose.html

		Generated not in repo:
		/htdocs (build location, empty directory/file)
			geomoose.html (rename to index.html)
			geomoose/includes.js merge into geomoose.js
			geomoose/geomoose.js

			/php/

			/images
			/cursors

			/skins
			/css
			/extensions
			/projections
			/site
				includes.js
				site.css

	geomoose-js (The core GeoMoose HTML5 application)
		LICENSE
		README.md
		/htdocs/build (ignore)
		/htdocs
		/htdocs/geomoose
		/htdocs/libs/OpenLayers -> openlayers2
		/htdocs/libs/dojo -> dojo
		/htdocs/libs/proj4js -> proj4js-amd.amd
		Add Makefile (replaces patch_dojo.sh) (Build into `pwd`/build)
		/ntdocs

	geomoose-services (Server side services)
		LICENSE
		README.md
		/htdocs/php -> /php

	geomoose-docs (sphinx only, natural docs removed)
		LICENSE
		README.md
		-> sphinx-docs

   /art (art/logos for GeoMoose project)

/ms4w -> goes away into /geomoose/Makefile
geomoose2_httpd.conf -> Sphinx Page
ms4w_geomoose2_httpd.conf -> /geomoose/Makefile
```