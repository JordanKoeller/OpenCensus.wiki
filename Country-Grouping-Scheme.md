I'm trying to plan out exactly what the "grouping" system should look like.

## User Experience
  + Pie charts should be able to automatically group countries together so the user never sees an unreasonable number of slices in the pie chart (say more than 8).
  + A user can select a slice of the pie chart and "zoom in" on it, so the contents of that pie chart take up the entire pee chart now.
    + Similar aggregation can be done with the LineChart. Perhaps they should be linked?
    + Some visual indication should be given to represent the percentage of the total immigration the selected slice represents.
    + The user can "lock" a slice(s) in the pie chart such that all the other wedges will re-distribute like in bullet 1, but the locked slice(s) will always persist.

## How I will achieve these goals
  + State consolidation. I should put the state in a class with helpful functions to "pull out" specific representations of data.
  + A hierarchical grouping scheme, consisting of groups like (GROUPS FROM LAMBDA):
    + continents
    + cardinal regions (West Asia, Middle-east, Southeast Asia, etc.)
    + Countries
  + Country highlighting and "othering". If a country comprises more than some percentage of total immigration (say 10%), should give that country a slice of the pie and group all the other countries into a "Rest of Region/Continent/World" slice.