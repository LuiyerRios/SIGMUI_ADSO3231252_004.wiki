|Name|Display of available areas|
|----|------------|
|Description|As a driver, I want to see the available blue zones on a map so I can decide where to park.|
|Acceptance criteria|Display map with defined areas, Indicate estimated occupancy (High, Medium, Low), Allow selection of area to view rates, Update availability in real time.|
|Erros cases|-User: If the user has GPS disabled, the system should display a warning: “To view nearby areas, please enable your location” and center the map on a generic point in the city.  -System: If the Maps API fails to load, the system should display a message: “The map could not be loaded. Check your internet connection.” -System: If the real-time availability service fails, the zones should be displayed in gray with the message: “Occupancy information temporarily unavailable.”   -System: If the user is in an area without Blue Zone coverage, display a marker or warning: “There are no parking zones enabled at your current location.”|
|Mockups|Interactive mapa interactivo|


Review


|Criterion|Comment|
|----|------------|
|Complete|Define map display, occupancy levels, rate queries, real-time updates, and multiple error cases (GPS, API, coverage, real-time service).|
|Consistent|It is consistent with HU-004 (Start parking time), as the user needs to view zones before starting parking.|
|Negotiable|The map technology (Google Maps, OpenStreetMap), update frequency, and how occupancy is displayed can be discussed without affecting the objective.|
|Valuable|It allows users to make informed decisions about where to park, improving the experience and optimizing occupancy in areas.|
|Esteemed|The scope is well defined: integration with map APIs, occupancy service, and rate visualization. This facilitates technical estimation.|
|Small|It can be developed in a sprint. If it grows in complexity, the real-time update could be split off as a later enhancement.|
|Verifiable|It can be validated by checking map loading, correct display of areas, occupancy updates, and response to defined failures.|