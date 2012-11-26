## Overview

This document describes the user interfaces used by bus riders to track buses in real time. It also outlines the steps required to perform various actions such as searching, vehicle tracking etc with screen shots.

## Desktop interface

This type of user interface can be accessed using a web browser on desktop. When the application is accessed by navigating to http://bustime.mta.info/, the main page is rendered as shown below

![Bustime Main Page](images/screenshots/user/bustime-main.png)

As shown in the screen shot, BUS CIS opens page with a map and search box on the left. It also shows some popular routes as example searches. The map also has zooming and panning controls which can be used for respective functions if required. Bus CIS system is also available on mobile and SMS. The overview of these services can be found by clicking **Mobile Web** and **SMS** links at the bottom. 

If a user is not sure where to start, he/she can always click **New to Bus Time?** link. Clicking on this link opens an instructions dialog next to search box on the left. This is shown in the image below

![Instructions Page](images/screenshots/user/usage-instructions.png)

The dialog contains instructions required to start using the system such as typing a bus route or stop code in the search text box. This serves as a good starting point for the user. Hovering over the stop code hyper link in the instructions dialog, a user can see the definition of stop code and also instructions on where to find the stop code on the bus stop. This is shown in the image below.

![Stop code instructions Page](images/screenshots/user/stop-code-instructions.png)

A user can start by typing the route in search text. The search control populates the suggestions matching the user's route text as user starts typing the route name. User can then select a route from the suggested routes. Otherwise he/she can continue typing and hit 'Enter' or click magnifying glass image on the right of search text box. Once route is entered and search clicked, the map gets populated by buses in service on that route as shown below

![Route selection Page](images/screenshots/user/route-selection.png)

As shown in screen shot, the map is populated with buses running in both the directions on the given route. The bus image is displayed with direction indicator to specify bus' current direction on that route. The map updates frequently to reflect the most recent bus status on the route. The system also displays bus service in both the directions on that route below the search text. The user can click on the required service depending on the direction they are travelling to get more details of the buses en route as shown in the following figure

![Service selection Page](images/screenshots/user/service-selection.png)

Clicking on required service expands the selection and displays a list of stops on that route for the selected service. User can then click on the stop of interest  from the list. Clicking on a particular stop opens up a details box for that stop on the map. As shown the details box consists of the stop code, buses en route to the stop with their head sign and the distance of each bus from the stop. User can zoom into the map around the selected stop by clicking **Center & Zoom Here** link on the details box. The time when data was last updated is displayed on the right corner. This box is also updated frequently to display the most recent data to the user. Clicking on the head sign of the bus en route shows more details on the map as well by zooming in as shown below

![Zoom Page](images/screenshots/user/details-zoom.png)  

After head sign is clicked, the system displays more details by zooming in around the required stop area on the map. All the stops are displayed as green dots with the details box showing all the data as before. The system also shows "Other Routes" available on the left pane below service links in case user is interested in searching them. This information is also displayed on the details box. 

The system can also be used by searching stop code, intersection or location instead of searching a route.

## Mobile Interface

This section is describes mobile interface in brief as the information given by the system is the same as the desktop interface. This type of user interface can be accessed using web browser in a smart phone or tablet. When the application is accessed by navigating to http://bustime.mta.info/, the request is directed to the mobile version and the main page is rendered as shown below

![Bustime Mobile Main Page](images/screenshots/user/mobile-main.png)  

As shown in the screen shot, the main page contains a search text box for searching route, stop code etc along with example searches just like the desktop version. It also contains **Nearby Stops** and **Nearby Routes** buttons for location aware browsing. These buttons return nearby stops and routes respectively based on the current location of the user. Entering a route in the search box shows the results as shown in the images below.

![Mobile Route search Page](images/screenshots/user/mobile-route-search.png)  

![Mobile Route search Page](images/screenshots/user/mobile-route-search-2.png)

The results page shows service in both directions on the entered route. It also shows the stops for each service on the same page. If the stops have buses approaching, the bus status is updated next to the stop name. The page also has a "Refresh" button which shows when the data was last updated. The page is updated frequently to display the latest data but can also be updated on demand by clicking this button. Clicking on a stop displays the bus status for that stop as shown below

![Mobile stop click Page](images/screenshots/user/mobile-stop-click.png)

Clicking on the stop displays bus status for that stop and distance of the approaching bus from that stop.

The system can also be used by searching stop code, intersection or location instead of searching a route.