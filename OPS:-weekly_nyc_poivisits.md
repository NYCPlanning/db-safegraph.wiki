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
| visits_by_day     | `int`    | visits_all_days          | 150     | Sum of the number of daily visits made to that point of interest during the given week |
| raw_visit_counts     | `int`    | visits_total          | 160     | Total (raw) weekly visits as reported by SafeGraph -- frequently greater than the sum of visits specified as happening on each day  |
| raw_visitor_counts     | `int`    | visitors_total          | 160     | Total (raw) weekly visitors as reported by SafeGraph |
| visits_by_day     | `int`    | max_visits_per_day          | 40    | Maximum daily visits within the week |
| visits_by_day     | `int`    | min_visits_per_day          | 0    | Minimum daily visits within the week |
| visits_by_each_hour     | `int`    | max_visits_per_hour          | 10    | Maximum visits in an hour within the week |
| visits_by_each_hour     | `int`    | min_visits_per_hour          | 0    | Minimum visits in an hour within the week |
| median_dwell     | `numeric`    | median_dwell          | 38.0    | Median dwell time for a visit in minutes |


