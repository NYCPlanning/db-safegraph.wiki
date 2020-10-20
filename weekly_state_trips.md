### Table name: social_distancing/weekly_state_trips

Output the number of trips between NYC and each state.

| Input field name | Data Type   | Output field name | Output example | Description |
|------------------|-------------|-------------------|----------------|----------------|
| date              | `IYYY-IW`    | year_week               | 2020-30    | Week of the year and the year |
|-              | `text`    | origin               | NYC   | Origin state fips or NYC |
|-         | `text`    | destination               | 01     | Destination state fips or NYC |
| -              | `numeric`    | weekday_trips               | 100    | Number of trips made from origin county to destination county on the weekdays |
| -              | `numeric`    | weekend_trips               | 50    | Number of trips made from origin county to destination county on the weekend |
| -              | `numeric`    | all_trips               | 150    | Total number of trips made from origin county to destination county for the given week |