# PL/SQL
1. Procedural Language extension for SQL
1. Far more powerful than plain SQL
1. [Tutorial](http://infolab.stanford.edu/~ullman/fcdb/oracle/or-plsql.html) 

## Functions
```sql
CREATE FUNCTION sales_tax(subtotal real) RETURNS real AS 
$$
DECLARE
    var real;
BEGIN
    RETURN subtotal * 0.06;
END;
$$ LANGUAGE plpgsql;
```

## Procedure
```sql
DO $$
DECLARE
    node nodes%rowtype;
BEGIN
...
END $$;
```

# Administration
* start/stop
    * `cmd` as Administrator
    * `net start|stop postgresql-x64-9.5`

# Performance
* `SHOW ALL, SHOW <param>` - shows current settings
* `ALTER SYSTEM SET <param>=<value>` - change settings
* `ALTER SYSTEM RESET ALL|<param>` - resets to default
* Change in config ...PostgreSQL\<version>\data\postgresql.conf

## Variables
* checkpoint_segments checkpoint_completion_target
    * Size of WAL segment is 16MB
    * Number of WAL segments per every checkpoint (def 3)
    * 10 is ok, 32 to 256 in heavy-write systems
* effective_cache_size
    * Query cache size
    * ½ - ¾ of available RAM
* maintenance_working_mem
    * Create index, alter table etc.
    * Only one at a time, safe to set large
* max_connections
    * Number of connections available, for thousands seek supportive thread-pool software
* shared_buffers
    * Data cache size
    * ¼ of available RAM on Unix or 64-512MB on Windows
* wal_sync_method_wal_buffers
    * For heavy writes
    * 1MB is ok, 1/32 of shared_buffers is also ok
* work_mem
    * Size per every connection (even per table merge sort)

### Reference
* [https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server](https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server)

## Large inserts
* [official documentation](http://www.postgresql.org/docs/9.4/static/populate.html) 
* The fastest command is COPY
    * [copy documentation](http://www.postgresql.org/docs/9.4/static/sql-copy.html)
    * Between file and database
    * [http://rostislav-matl.blogspot.cz/2011/08/fast-inserts-to-postgresql-with-jdbc.html](http://rostislav-matl.blogspot.cz/2011/08/fast-inserts-to-postgresql-with-jdbc.html)
* PREPARE with INSERT, then EXECUTE
    * [prepare statement documentation](http://www.postgresql.org/docs/9.4/static/sql-prepare.html ) 
    * [execute statement documentation](http://www.postgresql.org/docs/9.4/static/sql-execute.html) 

# Memory
* Uses `C:\users\%username%\Appdata\Temp` as a temporary folder for inserts etc. - may fail on low memory
    * Possible solution
        * Trick it by a symlink
        * Delete all from `C:\Users\%username%\AppData\Local\Temp`
            * Turn off Control Panels -> Programs and Features -> Turn Windows Features on and off -> Print and Document Services -> Windows Fax and Scan
        * `mklink /J C:\Users\%username%\AppData\Local\Temp D:\Temp`

# Features
## Hstore
* [http://stormatics.com/howto-handle-key-value-data-in-postgresql-the-hstore-contrib/ ](http://stormatics.com/howto-handle-key-value-data-in-postgresql-the-hstore-contrib/ )

# Functions
## Arrays
* [http://www.postgresql.org/docs/current/static/functions-array.html ](http://www.postgresql.org/docs/current/static/functions-array.html )
* Contains (`ARR1.contains(ARR2)`)
    * `ARR1 @> ARR2`
    * Arrays only (both)

# Notes
* Auto-increment index [http://dba.stackexchange.com/questions/1281/how-do-i-specify-that-a-column-should-be-auto-incremented-in-pgadmin ](http://dba.stackexchange.com/questions/1281/how-do-i-specify-that-a-column-should-be-auto-incremented-in-pgadmin )

# PostGIS expansion
## Description
* Database solution for spatial geodata
* [http://postgis.net/install/](http://postgis.net/install/)
* [http://workshops.boundlessgeo.com/postgis-intro/introduction.html](http://workshops.boundlessgeo.com/postgis-intro/introduction.html)
* [http://postgis.net/docs/manual-2.2/reference.html#Geometry_Processing](http://postgis.net/docs/manual-2.2/reference.html#Geometry_Processing) 
* [ftp://ftp.uni-duisburg.de/GIS/PostGIS/docs/postgis-power.pdf](ftp://ftp.uni-duisburg.de/GIS/PostGIS/docs/postgis-power.pdf) 

## Installation
* pgAdmin -> create new database
* Follow instructions [here](http://ksmapper.blogspot.cz/2011/04/parse-planet-into-pgsnapshot-database.html)
* (run several scripts etc)
    * `psql -d postgis -f C:\Program Files\PostgreSQL\9.5\share\contrib\postgis-2.2\postgis.sql`
    * `psql -d postgis -f C:\Program Files\PostgreSQL\9.5\share\contrib\postgis-2.2\spatial_ref_sys.sql`
    * `psql -d postgis -f C:\Program Files\PostgreSQL\9.5\share\contrib\postgis-2.2\hstore-new.sql`
    * `psql -d postgis -f C:\Program Files (x86)\osmosis\script\pgsnapshot_schema_0.6.sql`
    * `psql -d postgis -f C:\Program Files (x86)\osmosis\script\pgsnapshot_schema_0.6_linestring.sql`
    * If not working, run them just like regular SQL
    * For hstore_new use `CREATE EXTENSION hstore;`
* Create authentication file (dbauth.txt)
```
host=localhost
database=postgis_prague
user=postgres
password=password
```
* Run: `osmosis --read-pbf prague.pbf --log-progress --write-pgsql authFile=dbauth.txt`

## Parsing process
* [http://postgis.net/docs/manual-2.2/reference.html#Geometry_Processing](http://postgis.net/docs/manual-2.2/reference.html#Geometry_Processing)

1. Upload data to the database
1. Create table for road types
1. Create table for states, road types and speed (in,out)
1. Create view for valid ways
1. Create view for nodes (forall valid ways - forall nodes w++, first and last ++ <= blind? streets)
1. Create new table for valid nodes (id, osm_id, point, inside, state, additional)
1. Insert nodes (w>1) from view into valid_nodes
1. Create new table for edges (id, osm_id, paid, oneway, length, speed, speed_backward, road_type, inside (default false), state, geometry)
1. Insert edges into edges table (forall valid ways, forall nodes in valid_nodes ST_Split(way, valid_node).first -> edges, .second -> continue)
1. Split edges based on areas (for all edges ST_Intersection with area polygon -> split)
1. Add speed to all edges inside (forall edges inside set inside = true, speed (if null) = find default speed for road type in state)
1. Add speed to all the remaining edges (=> outside) (forall edges where outside=true, set speed (if null) = find default speed for road type in state)
1. Split nodes based on turn restrictions

## Functions
* Geometrycollection [ST_Split](http://postgis.net/docs/manual-2.2/ST_Split.html)(geometry what, geometry where)
    * Requires a geometry and a point/line as a point of split
    * Requires consistent SRID, see ST_SetSRID
    * WARNING: Floating point errors, see ST_Snap
    * WARNING: Does not order result, kind of useless
* Geometry [ST_SetSRID](http://postgis.net/docs/ST_SetSRID.html)(geometry, int srid)
    * Sets SRID to given geometry (4326 is standard WSG84)
* Geometry [ST_Snap](http://postgis.net/docs/ST_Snap.html)(geometry what, geometry reference, float eps)
    * Snaps the given geometry to the reference with an eps tolerance (useful when using floating point numbers - splits, intersections etc)
* [geometry_dump](http://postgis.net/docs/geometry_dump.html)[] [ST_Dump](http://postgis.net/docs/manual-2.2/ST_Dump.html)(geometrycollection)
    * Splits collection into multiple row (similar to unnest)
* Geometry_dump
    * Call (ST_Dump(...)).geom to obtain geometry
* PostGIS tips
    * http://2010.foss4g.org/presentations/3369.pdf
* [ST_Length](http://postgis.org/docs/ST_Length.html)(geometry/graphy, boolean spheroid)
    * Force geographical calculation by providing true as a 2nd parameter
* [ST_Contains](http://postgis.org/docs/ST_Contains.html)
    * Works for Polygons, create polygon from linestring, not union of linestrings
    * Connect polygon adding first point to the end of the linestring
* [ST_Intersects](http://postgis.org/docs/ST_Intersects.html)
    * Checks whether the two geometries intersect
    * Is the point a part of the line?
* [ST_ClosestPoint](http://postgis.net/docs/ST_ClosestPoint.html)
    * Finds closest point on geometry1 to geometry2

## Features
### Indexes
* http://revenant.ca/www/postgis/workshop/indexing.html 
* One of the biggest advantages of PostGIS

### Notes
* Geometry stored as `MULTILINESTRING` (EWKB)
