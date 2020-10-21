## ops/weekly_nyc_poivisits_by_visitor_home_cbg

Contains total weekly visit counts for each POI within NYC, broken down by the home census block group of the visitors

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| safegraph_place_id              | `text`    |       safegraph_place_id          |  sg:a09007d34fce49208fcb8287d31d6ae9	  | Unique Safegraph ID|
| date_range_start / date_range_end  | `IYYY-IW`    | year_week               | 2020-30    | Week of the year and the year |
| location_name | `text` | poi | Hospital For Special Surgery | Name of the POI |
| poi_cbg             | `text`    | poi_cbg               | 360470792003 | Census block group of POI |
| visitor_home_cbgs | `text` | visitor_home_cbg | 360470792003 | Census block group considered "home" for the devices visiting the POI |
| raw_visit_counts       | `int`    | visits              | 100     | Number of visits made to that point of interest during that week by people whose home is the in the cbg visitor_home_cbg |
