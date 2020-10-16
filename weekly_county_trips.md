### social_distancing/weekly_county_trips 
Contains the number of trips between counties for all counties in NY, NJ, PA, CT, RI, MA, VT, and NH. Aggregated to weekly counts.

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| date              | `IYYY-IW`    | year_week               | 2020-30    | Week of the year and the year |
|-              | `text`    | origin               | 36061   | Origin county |
|-         | `text`    | destination               | 36085     | Destination county |
| -              | `numeric`    | weekday_trips               | 100    | Number of trips made from origin county to destination county on the weekdays |
| -              | `numeric`    | weekend_trips               | 50    | Number of trips made from origin county to destination county on the weekend |
| -              | `numeric`    | all_trips               | 150    | Total number of trips made from origin county to destination county for the given week |