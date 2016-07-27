## Description
* Embedded database
* Supported on Android

# SpatiaLite
## Description
* OpenGIS extension for SQLite

## Installation
### Windows
* Download mod_spatialite
    * http://www.gaia-gis.it/gaia-sins/windows-bin-amd64/ 
    * http://www.gaia-gis.it/gaia-sins/windows-bin-x86/ 
* Extract into `.../windows/system32` or see below
    * The below does not work entirely, still all the other libraries are required and need to be in path
    * Requires sqlite3 installed and working in path
* `SELECT load_extension('/path/to/library/mod_spatialite.dll')`
    * Note: always use “/” as a path delimiter, even on Windows
    * Also use absolute path, relative leads to “`/system32`” or “`<linux-equivalent>`”
* `SELECT InitSpatialMetadata()`

## Tools
### Sqlite analyzer
* Performs analysis of the given sqlite file
* This file contains information about each table, the space it takes, the spaces its indices take etc.

## Features
### Geometry columns
```sql
SELECT AddGeometryColumn('table_name','column_name',4326,'LINESTRING','XY')
```

### Geometry index
```sql
SELECT CreateSpatialIndex('table_name','column_name')
```

### SpatialIndex filtering
* Filtering is different from other regular RDBM, it is not implicit for the geospatial functions
* Every row with a SpatialIndex has a ROWID
* SpatialIndex is a separate table of indexes
* Example:
```sql
WHERE table.ROWID IN(
    SELECT ROWID FROM SpatialIndex
    WHERE f_table_name = 'table_name'
    AND search_frame = geometry
)
```
* For a certain area:
    * `BuildCircleMbr(x, y, distance, SRID)` -- replace the geometry
    * Example:
        * `BuildCircleMbr(14.422356 , 50.098952 , 0.001  ,4326)`

## Troubleshooting
### [geom-type or SRID not allowed]
#### Probable cause
* Make sure 4326 is allowed (see InitSpatialMetadata())
* PreparedStatement in form of `(..., ST_GeomFromText(‘?’,4326))` or `(..., ST_GeomFromText(?,4326))` and set like `setString(..., “‘“ + geom + “‘“);`

#### Solution
* Use following prepared statement and setter:
    * `(..., GeomFromText(?,4326))`
    * `setString(...,geom); // POINT(...), no ‘POINT(...)’`