# Task 3: Journey Planner in JavaScript

Live page: https://anilkoottanad.github.io/journey-planner/

## How does the program find a boat?

The page loads the jetties and trips from `data/network.json` and fills the From and To lists. When I press "Show boats", it first checks that the two places are different. It then goes through every trip in the file. For each trip it looks for a departure from the From jetty. Next it looks only at the later stops of that trip for an arrival at the To jetty. If both are found, the trip is a direct boat. The boats are sorted by departure time and shown with their arrival time, route and days. If none are found, the page says there is no direct boat.
