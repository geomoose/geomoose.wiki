https://web.libera.chat/?channels=#geomoose

### Previous Meeting
  * Review notes: https://github.com/geomoose/geomoose/wiki/PSC-Meeting-2021-11-19

### Attending
Dan excused, Brent excused, tchaddad, klassenjs, jmckenna, EliL, 

### Agenda 

- Issue management/clean up is very helpful.  Please help on this 
  * Makes current things more apparent
  * Maybe note your top three issues: https://github.com/geomoose/gm3/issues/696, https://github.com/geomoose/gm3/issues/678

- New release (3.8.1)
  * Maybe in January
  * Dependencies upgrades?

- MS4W 5.0-beta1 available
  * some GeoMoose users are already upgrading
  * https://ms4w.com/release/experimental/ms4w_5.0.0_beta1.zip
  * major PROJ changes, need testing: 
    * installed in /ms4w/share/proj
    * grids installed in /ms4w/share/proj/grids
  * need to test/verify grid use / accuracy
  * Adding custom proj: `projinfo "+proj=lcc +lat_2=44.88333333333333 +lat_1=45.13333333333333 +lat_0=44.79111111111111 +lon_0=-93.38333333333334 +x_0=152400.3048 +y_0=30480.0610 +unit=sft +to_meter=0.30480060960122 +a=6378418.941 +b=6357033.310 +type=crs +title=Ramsey County Coordinates" --output-id STPAUL:200068 -o SQL -q --dump-db-structure | sqlite3 proj_stpaul.db` Then set the environment variable PROJ_AUX_DB=/path/to/proj_stpaul.db

- Item 3
  * note 1

### Next Meeting
 