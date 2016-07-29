* [Why PostgreSQL](https://github.com/blahami2/routing-sql/wiki/FAQ#why-postgresql)
* [Why SQLite?](https://github.com/blahami2/routing-sql/wiki/FAQ#why-sqlite)
* [Why two database engines?](https://github.com/blahami2/routing-sql/wiki/FAQ#why-two-db-engines)
* [How to import OSM data into PostgreSQL](https://github.com/blahami2/routing-sql/wiki/FAQ#how-to-import-osm-data-into-postgresql)
* [What does the PostgreSQL database contain after the osmosis import?](https://github.com/blahami2/routing-sql/wiki/FAQ#what-does-the-postgresql-database-contain-after-the-osmosis-import)
* [How to filter/process the data?](https://github.com/blahami2/routing-sql/wiki/FAQ#how-to-filterprocess-the-data)
* [How to move data from PostgreSQL to SQLite?](https://github.com/blahami2/routing-sql/wiki/FAQ#how-to-move-data-from-postgresql-to-sqlite)
* [How to create an SQLite file for the application to use?](https://github.com/blahami2/routing-sql/wiki/FAQ#how-to-create-an-sqlite-file-for-the-application-to-use)
* [Are there any tools for the database management?](https://github.com/blahami2/routing-sql/wiki/FAQ#are-there-any-tools-for-the-database-management)
* [How to modify SQLite database for Contraction Hierarchies algorithm?](https://github.com/blahami2/routing-sql/wiki/FAQ#how-to-modify-sqlite-database-for-contraction-hierarchies-algorithm)

# Why PostgreSQL?
* Free
* GIS support (via [PostGIS](http://postgis.net/install/))
* PL/SQL support (for advanced scripts)

# Why SQLite?
* Free
* GIS support (via [SpatiaLite](http://www.gaia-gis.it/gaia-sins/))
* Embedded
* Android support

# Why two db engines?
* PostgreSQL supports high-level scripting via PL/SQL, is highly customizable, uses standard SQL and therefore is suitable for the data processing phase
* SQLite is on the other hand lightweight, fits into a single file and is supported by Android, which makes it suitable for simple application usage

# How to import OSM data into PostgreSQL
* [osmosis](http://wiki.openstreetmap.org/wiki/Osmosis) - tool for OSM data parsing
    * `osmosis --read-pbf %inputpbf% --buffer --log-progress --write-pgsql host=%dbhost% database=%database% user=%dbuser% password=%dbpassword% dbType=postgresql`

# What does the PostgreSQL database contain after the osmosis import?
* All the osm data or
* Reduced data via
    * `osmosis --read-pbf %inputpbf% --buffer --log-progress --tf accept-relations type=boundary,restriction --tf accept-ways highway=* access=* --tf reject-ways highway=motorway,motorway_link access=no,private,agricultural,forestry,emergency,psv,delive ry --tf reject-relations --used-node --write-pbf  outputpbf%`

# How to filter/process the data?
* Filtering shown above
* Processing via multiple tools and scripts in this repository
    1. Osmosis
    1. Tables, inserts, functions, indices, views
    1. Splitting ways into edges
    1. Determining administrative areas
    1. Turn restrictions
        * Graph expansion
        * Turntables

# How to move data from PostgreSQL to SQLite?
* Use parser
    * [https://github.com/blahami2/routing-parser](https://github.com/blahami2/routing-parser)
    * parses only actual routing data (subset of the OSM and processed data)

# How to create an SQLite file for the application to use?
1. Download the `.pbf` (or `.osm`) file (for example [here](http://extract.bbbike.org/))
1. Download the scripts from this repository
1. Edit and run `runner.bat`
1. Download the parser [here](https://github.com/blahami2/routing-parser)
1. Build and run `java -jar target/parser-1.0-SNAPSHOT-jar-with-dependencies.jar "data_type=parsed" "source_db_file=...\postgresql.properties" "target_sqlite_file=...\spatialite.properties"`
    * Edit before executing

# Are there any tools for the database management?
* PostgreSQL
    * pgAdmin III - comes with the PostgreSQL installation
* SQLite
    * Spatialite_gui - SQLite manager with the SpatiaLite extension support
        * [Windows 64bit version](http://www.gaia-gis.it/gaia-sins/windows-bin-amd64/)

# How to modify SQLite database for Contraction Hierarchies algorithm?
* Provide preprocessor to the `ContractionHierarchiesRW` class
    * Automatically detects whether the data are available or not
    * Performs preprocessing if necessary
* Code snippet
```java
ContractionHierarchiesPreprocessor preprocessor = new ContractionHierarchiesPreprocessor( new NeighboursOnlyRecalculationStrategy() );
preprocessor.setEdgeDifferenceCalculator( new SpatialHeuristicEdgeDifferenceCalculator( graph.getNodeCount() ) );
ContractionHierarchiesDataRW dataRw = new SqliteContractionHierarchiesRW( properties );
PreprocessedData preprocessedData = dataRw.read( new SimpleChDataFactory( graph, distanceType ), graph, preprocessor ); // launches preprocessing
```