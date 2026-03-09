|Name|Display of available areas|
|----|------------|
|Description|As a driver, I want to see the available blue zones on a map so I can decide where to park.|
|Acceptance criteria|Display map with defined areas, Indicate estimated occupancy (High, Medium, Low), Allow selection of area to view rates, Update availability in real time.|
|Erros cases|-User: If the user has GPS disabled, the system should display a warning: “To view nearby areas, please enable your location” and center the map on a generic point in the city.  -System: If the Maps API fails to load, the system should display a message: “The map could not be loaded. Check your internet connection.” -System: If the real-time availability service fails, the zones should be displayed in gray with the message: “Occupancy information temporarily unavailable.”   -System: If the user is in an area without Blue Zone coverage, display a marker or warning: “There are no parking zones enabled at your current location.”|
|Mockups|Interactive mapa interactivo|



