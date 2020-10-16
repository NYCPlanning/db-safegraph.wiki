## poi/weekly_nyc_poivisits

Weekly visit count for points of interests within NYC.

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| date_range_start / date_range_end  | `IYYY-IW`    | year_week               | 2020-30    | Week of the year and the year |
| location_name              | `text`    | poi               | Sears   | Name of the point of interest |
| address              | `text`    | address               | 120 Broadway   | Address of POI from Safegraph|
| poi_cbg             | `text`    | poi_cbg               | 360470792003 | Census block group of POI |
| naics_code           | `text`    |  naics_code             |  611110  | NAICS 6-digit sector code |
| visits_by_day       | `int`    | visits _weekday              | 100     | Number of visits made to that point of interest on the weekdays of given week |
| visits_by_day         | `int`    | visits_weekend               | 50     | Number of visits made to that point of interest on the weekends of given week|
| visits_by_day     | `int`    | visits_total           | 150     | Number of visits made to that point of interest during the given week |
| latitude     | `double`    | latitude           | -73.89938034     | Latitude of the POI |
| longitude     | `double`    | longitude           | 40.89938034     | Longitude of the POI |