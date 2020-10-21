## ops/weekly_nyc_poivisits

Weekly visit count for points of interests within NYC. Simplified version of poi/weekly_nyc_poivitits

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| safegraph_place_id              | `text`    |       safegraph_place_id          |  sg:a09007d34fce49208fcb8287d31d6ae9	  | Unique Safegraph ID |
| date_range_start / date_range_end  | `IYYY-IW`    | year_week               | 2020-30    | Week of the year and the year |
| location_name | `text` | poi | Hospital For Special Surgery | Name of the POI |
| poi_cbg             | `text`    | poi_cbg               | 360470792003 | Census block group of POI |
| visits_by_day       | `int`    | visits _weekday              | 100     | Number of visits made to that point of interest on the weekdays of given week |
| visits_by_day         | `int`    | visits_weekend               | 50     | Number of visits made to that point of interest on the weekends of given week|
| visits_by_day     | `int`    | visits_total           | 150     | Number of visits made to that point of interest during the given week |