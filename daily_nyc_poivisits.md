## poi/daily_nyc_poivisits 

Contains the number of visits to individual POIs
   per day. It only includes POIs within NYC.

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| date_range_start / date_range_end  | `YYYY-MM-DD`    | date             | 2020-08-12    | Day of the week |
| location_name              | `text`    | poi               | Sears   | Name of the point of interest |
| address              | `text`    | address               | 120 Broadway   | Address of POI from Safegraph|
| poi_cbg             | `text`    | poi_cbg               | 360470792003 | Census block group of POI |
| naics_code           | `text`    |  naics_code             |  611110  | NAICS 6-digit code |
| visits_by_day       | `int`    | visits             | 100     | Number of visits made to that point of interest on that day |
| latitude     | `double`    | latitude           | -73.89938034     | Latitude of the POI |
| longitude     | `double`    | longitude           | 40.89938034     | Longitude of the POI |