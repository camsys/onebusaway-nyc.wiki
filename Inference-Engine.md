The inference engine provides/replaces the Automatic Vehicle Location (AVL) of a Bus Transit System.  Complex statistical algorthms combine a minimal set real-time data off the bus with static schedule data and match a given bus to a run, trip, and block.  This provides not only route information, but operational analytics like schedule deviation.  One side-effect of this implementation is inherent support for wildcat (unplanned) bus trips.

# Design
The inference engine is comprised of several modules:
* onebusaway-nyc-vehicle-tracking-webapp - provides the configuration, controllers, and views to deploy to a JEE web container as a Web Archive File (WAR). The webapp listens to the input queue which contains raw messages from buses, processes them in an individual thread per vehicle, and puts the inference output result on the output queue. The data structures involved are covered in [Inferred-Bus-Data](https://github.com/camsys/onebusaway-nyc/wiki/Inferred-Bus-Data) and [Real-time-bus-data](https://github.com/camsys/onebusaway-nyc/wiki/Real-time-bus-data). The Vehicle Tracking Webapp (VTW) also contains a simulator to simulate buses given the loaded bundle, a status screen to indicate the status of which buses the VTW is tracking and each vehicles' state, a page to manually change bundles upon request, and a "data debug" screen that lists likely problems with the loaded bundle (deprecated). 
* onebusaway-nyc-vehicle-tracking - the core inference engine, containing queue listening logic, inference record modules, inference logic and services, simulation services for playback, and queue output logic.
* onebusaway-nyc-transit-data-federation - aka the Transit Data Service (TDS) is embedded in the inference engine for faster querying of bundle data

**TODOJEFF** (from feedback) explain difference between core (the math portion) and the shell (the input/outputs/scaffolding) and relate to respective packages/classes.

Below are some of the core classes of the onebusaway-nyc-vehicle-tracking module:
* *VehicleLocationSimulationServiceImpl* - Provides the service which allows for playback (traces) of past inference runs
* *VehicleInferenceInstance* - provides methods to determine current state of particles **TODOJEFF** provide detail of code/structure for the actual inference alogrithm 
* *VehicleLocationInferenceServiceImpl* - updates inference state based on new real-time results, and enqueues results to the OutputQueueSenderServiceImpl
* *PartitionedInputQueueListenerTask* - subscribes to the real-time queue, looks up the depot of the vehicle recieved, and updates the vehicleLocationService if appropriate
* *OutputQueueSenderServiceImpl* - if operating in primary mode, serializes and publishes the inference results to the inference queue
* *NycRawLocationRecord* - represents data needed from real-time bus message
* *NycTestInferredLocationRecord* - represents the data inferred; the result of the process
* *MotionModelImpl* - Implementation of state transitions which occur in two ways: between runs and within a run.  Within run transitions are movements along the geometry of a trip or deadhead movement (not on a trip).  The distance-along measure is used to propagate the state.
* *JourneyStateTransitionModel* Detour and Stalled Status:
** Detour status is given when a vehicle previously in-progress, or already with a detour status, maintains movement in the general direction of a run and is not snapped to its trip's geometry.  A bus with observed GPS coordinates that is within (as of this date) 60 meters of its route geometry will not be considered detoured, but rather just normal IN_PROGRESS on that route.  The parameter determining the distance in which observations are snapped to a geometry is tripSearchRadius
** Stalled status is given when a vehicle is in-progress has not moved for more than a certain amount of time. The amount of time is defined by the _TODO_ parameter from the TDM's configuration API.  From one update to the next, a bus is considered not to have moved if the GPS coordinates of the 2 updates are not more than Z meters apart.
* *EdgeLikelihood*  Pertains to free movement and movement along edges (i.e. segments of the geometry of a trip).  Computations are based on estimated velocities; free movement assumes that the current average velocity is distributed normally around the previous observed average velocity, edge movement assumes that the average velocity along the edge is distributed normally around the average velocity per the surrounding stops and distance.  The variance is proportional to an acceleration error of 1 m/s.
* ScheduleLikelihood*  Schedule deviation is measured in minutes and modeled by a mixture of two [Student-T distributions](http://en.wikipedia.org/wiki/Student%27s_t-distribution): one for when run information does not match, another for when it does. Those distributions have parameters in [ScheduleLikelihood.java](https://github.com/camsys/onebusaway-nyc/blob/master/onebusaway-nyc-vehicle-tracking/src/main/java/org/onebusaway/nyc/vehicle_tracking/impl/inference/likelihood/ScheduleLikelihood.java#L39). 

## Bundles
Recall that a [Federated Transit Data Bundle](https://github.com/camsys/onebusaway-nyc/wiki/Desing-Document#Transit-Data_Bundle) is the internal represendation of GTFS and other schedule data.  The Inference Engine uses this interally for trip and block matching...TODO

### Bundle Switchover
As with all OneBusAway-NYC components that load a bundle, the Inference engine suports hot swappable bundle changes.  Specific to the Inference process however:

* Vehicles' inference state will only be reset if data has changed in the underlying bundle enough to require it.
* When a pick changes, the case above is imagined to possibly be ~100% of vehicles.

Other bundle considerations are common to all components and summarized in the [Bundle Management](https://github.com/camsys/onebusaway-nyc/wiki/Desing-Document#Bundle-Management) Section

## Inference Logic
*TODOJEFF* pull in this section https://wiki.camsys.com/display/obanyc/Current+Inference+Logic

An outdated data flow diagram of the inference logic:

![pilot inference logic](images/pilot-inference-logic.png)

**TODOJEFF** Update this data flow diagram or delete.

### Data Structures
Using its inference algorithms, the inference engine maintains and keeps up-to-date the following information (passed as an QueuedInferredLocationBean):

* DSC
* Block ID
* Distance along Block
* Trip ID
* Distance along Trip (calculated from distance along block)
* Phase (see below)
* Status (see below)
* Schedule Time
* Service Date
* Latitude
* Longitude
* Vehicle ID
* Record timestamp
* "Formal"/"Informal" inference flag ("formal" = a run-level match to the schedule was made, "informal" = everything else)

### Formal vs. Informal
TODOJEFF provide detail block vs trip matching

Distance along trip is set when a trip can be inferred via any method (operator + run match or simple DSC trip matching; "informal" inference), while schedule deviation is populated only when a run-level inference can be made--i.e. when an operator ID and/or run match is possible ("formal" inference).


### Operational Phases
The system assigns one of the following phases to each vehicle:
```
    AT_BASE: Vehicle is at depot.
        This state is assigned forcibly, and based only on the location being strictly within a base's geometry. Trip, block and run inference occur regardless, since in some instances it is important to maintain this information during its departure from the geometry.
    DEADHEAD_BEFORE: Non-revenue travel to the start of a block, typically from the depot.
        This phase is the initial state for inference and will often appear during IE resets. On these occasions, and when sampled states have near zero likelihood, DEADHEAD_BEFORE states without trip, block and run information will appear. These "empty" states are fixed at low likelihood and will arise in situations of ambiguity or error.
    LAYOVER_BEFORE: A pause before a block starts
    IN_PROGRESS: The vehicle is actively serving a block and trip and is located on a road in a trip.
    DEADHEAD_DURING: Non-revenue travel occurring during the course of a block,
        Instances in which this phase occur are:
            Travel between trip segments of a block
            Significant off-trip detour travel
            When an out-of-service DSC is reported during a scheduled revenue portion of a run.
    LAYOVER_DURING: A pause occurring near a layover location and within the course of a run.
    DEADHEAD_AFTER: Non-revenue travel from the end of a block back to the depot.
        This phase only occurs for formally inferred blocks.
    UNKNOWN: The vehicle is doing something unexpected.  This is a catch-all stqatus to ensure the phase is never empty; in typical usage it will not be observed.
```

Non-revenue information is inferred from the bundle's run information, and not independent non-revenue objects/information are used or maintained within the bundle.
Specifically, approximations are made regarding the non-revenue travel between trips through the distance between last and first stops of trips, and the departure and arrival times of those stops. These values are computed when required, and used to help determine if a state is in non-revenue travel or not. In particular, the time interval between last and first stops can be used to test if a state's schedule time implies a non-revenue phase. Similarly, the combination of distance and time interval allow the distance-along measure to infer non-revenue status. The distance-along is inherently tied to location for in-progress states, so that locations associated with a distance-along value are revenue travel, and non-revenue travel can be inferred by negation.

**One of the above states will always be assigned to a vehicle.**

TODOSAB:draw with a tool!
![phases time space map](images/phases_time_space_map.png)

### Bus/Block Space-Time Diagram
This diagram below illustrates the relationships between a bus block, trips within that block and driver runs that overlap the block. Time proceeds from left to right on the X axis. Space is collapsed into one distance dimension on the Y axis. Bus trips composing the block are dark blue lines. Driver run segments are the red, green and light blue lines. Grey callouts indicate places where non-GPS data in the Vehicle Location Message is expected to change. Specifically, Driver Login will update the operatorID and runID fields. Changes in DSC will update the destSignCode field.

![Space Time](images/SpaceTime.png)

### Inferred Terminal Locations and Layover States
Terminal locations are determined by searching a fixed radius around the current observation for a start or end stop of a trip.  The current implementation searches for start and end stops for trips within a 400m radius.  (See VehicleStateLibrary.java)

The layover states are inferred by their current motion state (i.e. in motion, or not), the currently inferred block state, and whether the vehicle is within a distance along the current block and from a terminal.  Specifically, when the vehicle is not in motion, within the terminal location, and after/before the last/first stop time:

* LAYOVER_DURING: when there is a trip that follows the current trip in the inferred block. 
* LAYOVER_BEFORE: when at the terminal location of the first stop in the inferred block.
* LAYOVER_AFTER: when at the terminal location of the last stop in the inferred block.

### Base Locations
A vehicle is at base when it is within a polygon in the [BaseLocations.txt](https://github.com/camsys/onebusaway-nyc/blob/master/onebusaway-nyc-admin-webapp/src/main/resources/BaseLocations.txt) file.

## Operational Statuses
The inference engine assigns one (or many, except in the case of "DEFAULT" and "BLOCKINF") of the following statuses to each vehicle:

* DEFAULT: The default, normal status.
* DEVIATED: The vehicle has deviated significantly from its normal route (threshold configurable).
* STALLED: The vehicle has not made any forward progress in a particular amount of time (configurable).
* BLOCKINF: A block-level inference has been made.

*At least one of these states will always be assigned to a vehicle.*

## Location Snapping
TODOJEFF: always seems to strong, perhaps IN_PROGRESS and LAYOVER_* phases instead?
Vehicle location will always be snapped to the route path (from transit graph/GTFS). The inference engines will provide snapped and raw latitude/longitudes to the Transit Data Service for the UIs to use when appropriate.


## Data Integration

### Vehicle/Run Matching Strategy using Operator Login Information
Vehicle operators log-in to the fare box with two pieces of information that are useful for the inference process: an operator ID (a 7 digit number), and a run ID, which consists of a "run-route" (usually 1-3 numbers) and a run number (1-3 numbers). 

*Operator ID*

The operator ID can be looked up in [service scheduled](Crew-Assignment-API) runs to find that operator's scheduled run ID, which can be used to match that operator/vehicle to the schedule (allowing the Inference Engine to be certain of which trip the vehicle is serving).

The only wrinkle here is that operator IDs can duplicate across agencies. To resolve this, we consult the agency ID of the vehicle that the operator is logging into, and assume the operator belongs to the same bus company/agency as the vehicle does, since labor rules typically ensure this is the case.

Operator IDs can also be mis-entered, leaving run ID available for use (see below).

*Run ID*

The Run ID is a combination of the "run route" and a run number.

The run route is usually (always?) the same as a bus route from that same depot, minus the "B", "M", "Q", etc. prefix, since the keyboards provided to operators do not have letters. The run-route is not necessarily the same route as any of the trips that may be part of the run. A wrinkle: for unscheduled trips, which do not have a run route, operator behavior is undefined. Some operators may log in with a run route that is all zeros, or ones, while other operators may choose a random number they like.

The run number is a completely numeric value, and should match the value in the schedule.

*The inference algorithm can use this combination of operator ID, run ID and data from crew assignment service to match a vehicle to the schedule, subject to the inference process that attempts to allow for noise in this data.*

### Fuzzy Run-Id Matching
*Parsed Formats*

1. The current implementation expects bundle Run-route's of the following regex format:
```
([a-zA-Z]+)0*(\\d*)[a-zA-Z]*
```
Example: http://rubular.com/r/hinmQKDuRO

2. Operator-entered Run-Id's are expected to have the format:
```
0*([0-9]+)-0*(\\d+)
```
Example: http://rubular.com/r/6670jxlQGq

*Implementation Details*

When a record with a new reported run-id is found the following is performed:

1. Check that the operator entered run-id has the form 2. Fail otherwise.
2. Create a synthetic operator-entered run-id from "$1-$2" of 2.
3. For each run-id in the bundle:
```
    3.1. If the run-route of the current bundle run-id is MISC, then create a synthetic run-id consisting of 999 and the bundle run-id's run-number, then find the Levenshtein distance between the synthetic run-id and the synthetic operator entered run-id.
    3.2.  Otherwise, create a synthetic bundle run-id from $1 of 1 and the run-number of the current bundle run-id, then find the Levenshtein distance between the synthetic operator-entered run-id.
```
4. Return a map of ordered Levenshtein distances to bundle run-id's.

All matches tied for the smallest Levenshtein distance are then considered "fuzzy matches" and used in inference.

*Example Walk-through*

1. Input: 044-030
2. Run-id's in Bundle: {X1-10, B63-5, X0102-80, S4469-30, MISC-98}
3.  Fabricated Bundle Run-id's: {1-10, 63-5, 102-80, 4469-30, 999-98}
4. Comparable Input Run-id: 44-30
5. Output: {2 -> {S4469-30}, 3 -> {X1-10}, 4 -> {X0102-80, B63-5}, 5 -> {MISC-98}}
6. The only fuzzy match that would be considered an candidate for assignment would be the one with the min Levenshtein distance among the set (i.e. 2) which is S4469-30

*Unit Tests*

Check out the unit tests [on github](https://github.com/camsys/onebusaway-nyc/blob/master/onebusaway-nyc-transit-data-federation/src/test/java/org/onebusaway/nyc/transit_data_federation/impl/nyc/RunServiceImplTest.java#L130)

### Fuzzy Events That Trigger Trip Re-Matching
The following events are thought to be useful in prompting the system to consider the idea that a vehicle's block assignment has possibly changed, and should be re-evaluated with currently available information:

* Operator-entered DSC, run ID or operator ID changes (received from vehicle every 30s).
* Operator assignment to a run changes in the crew assignment data.
* Vehicle deviates from its inferred route, beyond any distance that is thought to be a detour (location received from vehicle every 30s).

### High-Level Exception Condition Descriptions
1. Vehicles can be (re)assigned to a different run/trip/block at any point in their operational cycle: before leaving the depot, while at a layover, or even during service. If a change is not accompanied by an operator switch, no operator (re)login will occur--just a DSC switch. 
2. Vehicles can end service at any point in their operational cycle: while in layover, or even during service. When vehicles go out of service unexpectedly, DSC switches will almost always occur. A replacement vehicle may or may not be dispatched to finish the first vehicle's run.
3. Extra service ("wildcat") runs are never present in the schedule. These trips can only be matched to an itinerary via the DSC, and are not entered in the crew assignment service at all. Extra trips may be part of an existing run, or a completely new "run". 
4. Input data will be of varying quality, all with noise. Data, in order from most likely accurate to least likely accurate, might be: vehicle location, DSC, operator ID, operator run ID, with  DSC and operator ID being equally important.
