# Tips and tricks
## Variable (constant etc.)
```sql
SELECT SomeFunctionToCreateVariableValue FROM DUAL;
```
## IN clause
* Instead `JOIN` on the same table

# Examples
## Variable and IN
### Before
```sql
SELECT e.*, ST_Length(ST_LineSubstring(e.geom, 0, ST_LineLocatePoint(e.geom, ST_ClosestPoint(e.geom,e2.point))), true) AS distance_from_start, ST_Length(ST_LineSubstring(e.geom, ST_LineLocatePoint(e.geom, ST_ClosestPoint(e.geom, e2.point)),1), true) AS distance_to_end
FROM edges_view e
WHERE e.data_id IN (
    SELECT e.data_id
        FROM edges_view e
        WHERE ST_DWithin(ST_GeomFromText('POINT(14.5032054 50.1019719)',4326), e.geom, 300)
        ORDER BY e.geom <-> ST_GeomFromText('POINT(14.5032054 50.1019719)',4326)
        LIMIT 1)
```

### After
```sql
SELECT e.*, ST_Length(ST_LineSubstring(e.geom, 0, ST_LineLocatePoint(e.geom, ST_ClosestPoint(e.geom,e2.point))), true) AS distance_from_start, ST_Length(ST_LineSubstring(e.geom, ST_LineLocatePoint(e.geom, ST_ClosestPoint(e.geom, e2.point)),1), true) AS distance_to_end
FROM edges_view e
JOIN (
    SELECT e.data_id, x.point
        FROM edges_view e
        JOIN (select ST_GeomFromText('POINT(14.5032054 50.1019719)',4326) AS point) AS x ON true
        --WHERE ST_DWithin(x.point, e.geom, 300)
        ORDER BY e.geom <-> x.point
        LIMIT 1
) AS e2
ON e.data_id = e2.data_id
```