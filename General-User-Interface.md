## Overview

This document describes the interfaces used by bus riders to track buses in real time. It also outlines the steps required to perform various actions such as searching, vehicle tracking etc with screen shots.

##<a id="Desktop"></a> Desktop interface

This type of user interface can be accessed using a web browser on desktop. When the application is accessed by navigating to the required URL, the main page is rendered as shown below

![Bustime Main Page](images/screenshots/user/bustime-main.png)

As shown in the screen shot, the main page consists of a map and search box on the left. It also shows some popular routes as example searches. The map has zooming and panning controls which can be used for respective functions if required. Onebusaway-NYC system can also be used via mobile and SMS. The overview of these services can be found by clicking **Mobile Web** and **SMS** links at the bottom. 

If a user is not sure where to start, he/she can always click **New to Bus Time?** link. Clicking on this link opens an instructions dialog next to search box on the left. This is shown in the image below

![Instructions Page](images/screenshots/user/usage-instructions.png)

The dialog contains instructions required to start using the system, such as typing a bus route or stop code in the search text box. This serves as a good starting point for the user. User can view the definition of the stop code, and instructions on where to find the stop code on bus stop by hovering over the stop code hyper link in the instructions dialog. This is shown in the image below.

![Stop code instructions Page](images/screenshots/user/stop-code-instructions.png)

A user can start by typing route in the search text. Search control populates the suggestions matching user's route text as user starts typing. User can then select a route from the suggested routes and hit 'Enter' or click magnifying glass image on the right side of search text box. Once a route is entered and search clicked, the map gets populated by buses in service on that route as shown below

![Route selection Page](images/screenshots/user/route-selection.png)

As shown in the screen shot, the map is populated with buses running in both directions on the given route. Each bus image is displayed with a direction indicator to specify bus' current direction on that route. The map updates frequently to reflect most recent bus status on the route. The system also displays bus service in both directions on that route below the search text. User can click on the required service to get more details of the buses en route as shown in the following figure

![Service selection Page](images/screenshots/user/service-selection.png)

Clicking on the required service expands the selection and displays a list of stops on that route. User can then click on stop of interest  from the list. Clicking on a particular stop opens a details box on the map. As shown, the details box consists of the stop code, buses en route to the stop with their head sign and the distance of each bus from the stop. User can zoom into the map around the selected stop by clicking **Center & Zoom Here** link on the details box. The time when data was last updated is displayed on the right corner. This box is also updated frequently to display most recent data to the user. Clicking on head sign of the bus en route shows more details on the map as shown below

![Zoom Page](images/screenshots/user/details-zoom.png)  

After head sign is clicked, the system displays more details by zooming in required stop area on the map. All the stops are displayed as green dots with details box showing all the data as before. The system also shows "Other Routes" available on the left pane below service links. This information is also displayed on the details box. 

The system can also be used by searching stop code, intersection or location instead of searching a route.

##<a id="Mobile"></a> Mobile Interface

This section describes mobile interface in brief. Information given by the system is same as the desktop interface. This type of user interface can be accessed using web browser in a smart phone or a tablet device. When the application is accessed by navigating to the required URL, the request is directed to the mobile version and main page is rendered as shown below

![Bustime Mobile Main Page](images/screenshots/user/mobile-main.png)  

As shown in the screen shot, main page contains a search text box for searching route, stop code etc along with example searches just like the desktop version. It also contains **Nearby Stops** and **Nearby Routes** buttons for location aware browsing. These buttons return nearby stops and routes respectively based on user's current location. Entering a route in search box shows results as shown in the images below.

![Mobile Route search Page](images/screenshots/user/mobile-route-search.png)  

![Mobile Route search Page](images/screenshots/user/mobile-route-search-2.png)

The results page shows service in both directions on the entered route. It also shows the stops for each service on same page. If the stops have buses approaching, the bus status is updated next to the stop name. The page also has a "Refresh" button which shows when data was last updated. The page is updated frequently to display the latest data but it can also be updated on demand by clicking this button. Clicking on a stop displays the bus status for that stop as shown below

![Mobile stop click Page](images/screenshots/user/mobile-stop-click.png)

## Clicking on the stop displays inbound bus information as follows

**Buses en-route**

 Upcoming bus arrivals to this stop (bus routes in a single direction) are sorted by first arrivals and identified by

  A route direction: 1) the bus route id and 2) the bus direction/destination ('to E Midtown 57 St'). 
  Distance of a vehicle serving that route direction from the bus stop in miles, stops or distance-related terms, and optionally wraparound or pre-departure behavior.

**No buses en-route to this stop**

 Bus routes currently scheduled to run but with no nearby buses headed towards this stop. More specifically, routes where
  No buses are currently headed to this stop from the 1st stop in this direction, also called a 'terminal' of the route, AND
  No buses are headed to the terminal from within a threshold of X miles or 1 trip in the other direction (see Wraparound section below for specific information. Buses 'wraparound' at a terminal and change directions after a scheduled layover.)

**Not scheduled**

 Bus routes currently not scheduled to serve this stop at this time but that serve this stop at other times.

**Other stop information**

  - Stopcode (a unique 6-digit number identifying the bus stop)
  - [Service Alerts](https://github.com/camsys/onebusaway-nyc/wiki/Service+Alerts) (for any route directions the stop serves)
  - Stop Name (usually an intersection in NYC so this may not be unique among bus stops, especially nearby ones)

### Distance Based Measure/Display Thresholds

A simple decision rule will dictate if stops or miles are shown to the end user:

show distance in miles if and only if:
>(distance in miles to _immediate next stop_ is > D) OR 
>(distance in stops to current stop is > N AND distance in miles to current stop > E)

This is equivalent to:
>(distance in miles to _immediate next stop_ is <= D) AND 
>(distance in stops to current stop <= N OR  distance in miles to current stop <= E)

Show "approaching" if and only if:
>distance_in_miles to immediate next stop < P

show "at stop" if and only if:
>distance_in_miles to immediate next stop < T


Where D, N, E, P, T are values configurable through the admin console.

###Wraparound Behavior
The system shows information about buses which will turn around at a terminal before heading towards the current stop.  That is, when looking at a stop on an eastbound stop, the system will not only show eastbound buses that are inbound, but also westbound buses which are near the end of their run (at which point they will turn around and become eastbound buses).  This will appear in a stop result as the phrase
*"(+ scheduled layover at terminal)"*

###Pre-Departure Behavior
Pre-departure behavior depends on the formality of the inference for a given vehicle--if block level inference is present, the departure time for the next trip to be served is offered; if informal, no estimate is given. Terms used when pre-departure behavior is...

Formal:
"at terminal, scheduled to depart at HH:MM"

Informal:
"at terminal"


The system can also be used by searching stop code, intersection or location instead of searching a route.