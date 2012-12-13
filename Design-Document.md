## Overview

This document describes new software developed for the Onebusaway-NYC System. It provides design and architecture details of the system. It does not cover COTS (whether or not tailored and configured), or previously written and documented code.  

## Architecture

This section describes architecture of the system. 

![System Architecture](images/architecture-diagram-800.png)  

The components outlined by the diagram above are described briefly below.

### Queue server

The queue server runs two ZeroMQ queues which are used to pass messages between components, as well as an HTTP proxy application.  The bhs_queue contains "raw" (or relatively raw) Vehicle Location Messages as sent by the vehicles.  It is populated by the HTTP proxy application. The hardware on each bus sends its messages to the HTTP proxy application, which delivers them onto the bhs_queue.  Messages on this queue are consumed both by the inference engines and the report/archive server.

The inference output queue is populated with inferred location messages by the inference engine applications directly, and is read by the front-end CIS as well as the report/archive server.

### Inference engine

The Inference Engine consumes raw bus messages and produces (for each reasonably valid raw message) an inferred message, which it sends to the inference output queue.  An inferred message has been assigned to a block, run, phase, and trip, and has other attributes assigned as well, such as DSC, distance along trip/block, schedule deviation, etc.

There are multiple inference engines in the OBANYC infrastructure; currently two partitioned by depot map.  They all consume messages from a single bhs_queue and write to a single output queue.

### Front-end CIS

The Front-end CIS component consumes inferred messages, maintains current information on all known buses, and uses that information to answer queries from end users and render results, through various presentations.  There are multiple instances of front-end CIS servers in the OBANYC infrastructure, but they have identical responsibilities (with a minor caveat noted below).  The front-end CIS consists of several sub-components:

#### Transit data service

Transit Data Service is the component which consumes inferred messages, maintains current information on all known buses, and uses that information to answer queries from end users (via the presentation components).

#### Desktop web application

This application provides desktop and mobile interfaces to NYC bus riders to track buses in real time. It serves as a primary interface through which users interact with the system. This is described in detail in User Interfaces section below. 

#### SMS web application

The SMS web app handles and responds to incoming SMS requests (via Mobile Commons).  At the moment, this is the one component of the front-end that is assigned to a specific server.

#### API web application

The API web app receives and responds to API requests from third-party applications.

### Transit data manager

Transit Data Manager contains configuration information for the entire system, and serves as a gateway between external data and the OBA system.  This includes things like schedule data, service alerts, crew and depot information, etc. It also provides APIs to query vehicle data. [Interface Design Document](https://github.com/camsys/onebusaway-nyc/wiki/Interface-Design) describes these APIs in detail

### Report/archive

The Reporting and Archiving server consumes messages from both the raw and inferred queues and archives those messages to archive database. It provides APIs to query real time and historical data. These APIs are described in [Interface Design Document](https://github.com/camsys/onebusaway-nyc/wiki/Interface-Design).

### Admin

Admin component provides web interfaces for performing administrative tasks such as transit bundle building, vehicle status tracking, user management etc. The application can be accessed only by "admin" users having valid credentials in the system. 

## Design

This section describes detailed design of Onebusaway-NYC project. 

### External Interfaces

At the core of the Bus CIS server project is a commitment to open standards.  In general, this means:
* Transit Communications Interface Profiles (TCIP) XML or JSON,;
* Service Interface for Real Time Informaton (SIRI) XML; or
* well-documented JSON web services.

However, many of the Bus CIS Server services depend on other agencies/departments to provide data, which is often not in a standardized format. Bus CIS Server instead introduces conversion adapters to convert pre-formatted data into an open format.

[Interface Design Document](https://github.com/camsys/onebusaway-nyc/wiki/Interface-Design) lists all the inbound and outbound interfaces to Onebusaway-NYC system. The detailed description of the interfaces are provided in the pages liked to this document.

### Code Documentation

JavaDoc for Onebusaway-NYC project can be found on [http://developer.onebusaway.org/javadoc/modules/](http://developer.onebusaway.org/javadoc/modules/). Architecture section above gives high level overview of the various components of the system. The key services that comprise each component are described below.

#### Queue Infrastructure
Four modules make up the core queue infrastructure for the Bus CIS Server, each providing a utility on top of ZeroMQ's Java bindings found on [github.com](https://github.com/zeromq/jzmq)
* onebusaway-nyc-queue-subscriber - classes that aid in publishing and subscribing to the queue
* onebusaway-nyc-queue-realtime - model classes shared by other modules
* onebusaway-nyc-queue-broker - simple queue broker
* onebusaway-nyc-queue-http-proxy - converts HTTP POSTs to queue messages

Each module will be explained in brief detail.
##### onebusaway-nyc-queue-subscriber
The module presents some classes that make working with a publisher-subscriber queue easier, they are core classes to the http-proxy and other components that publish and subscribe to as the vehicle-tracking-webapp

##### onebusaway-nyc-queue-realtime
This module exists to solve a circular dependency betwee the queue-http-proxy and the queue-subscriber.  Its only class is the RealtimeEnvelope class, which is the JSON envelope the real-time TCIP-JSON bus data is placed inside.
* *RealtimeEnvelope* - A wrapper around the CcLocationReport TCIP-JSON real-time message.  This wrapper provides storage for (1) a synthetic Id (UUID) that allows this message to be tracked throughout the system
,(2) a timestamp (timeReceived) as to when the realtime message was received and hence when this wrapper was created, and (3) the realtime message itself (ccLocationReport)

##### onebusaway-nyc-queue-broker
This module provides an enterprise queue broker, that acts as a data sink (subscriber) for multiple publishers, and a data pump (publisher) for multiple subscribers.  It solves the problem of having N publishers know about M subscribers.
* *SimpleBroker* - A thin wrapper around ZeroMQ's Forwarder (Broker) appliance.  The wrapper provides for parameters to configure this per environment, with sane defaults.

##### onebusaway-nyc-queue-http-proxy
This module provides a proxy that takes the body of an HTTP POST and converts it to a queue message.  It assumes the message payload is JSON, which it alters slightly to wrap with a synthetic id and a timestamp.
* *BHSListenerServlet* - the proxy itself, implemented as a Java Servlet

#### Inference Engine
The inference engine is comprised of several modules:
* onebusaway-nyc-vehicle-tracking-webapp - provides the configuration, controllers, and views to deploy to a JEE web container as a Web Archive File (WAR).  **TODO** provide more detail here, describe simulation UI, webservices, etc.
* onebusaway-nyc-vehicle-tracking - the core inference engine, containing queue listening logic, inference record modules, inference logic and services, simulation services for playback, and queue output logic.
* onebusaway-nyc-transit-data-federation - aka the Transit Data Service (TDS) is embedded in the inference engine for faster querying of bundle data

**TODO** (from feedback) explain difference between core (the math portion) and the shell (the input/outputs/scaffolding) and relate to respective packages/classes.

Below are some of the core classes of the onebusaway-nyc-vehicle-tracking module:
* *VehicleLocationSimulationServiceImpl* - Provides the service which allows for playback (traces) of past inference runs
* *VehicleInferenceInstance* - provides methods to determine current state of particles **TODO** provide detail of code/structure for the actual inference alogrithm 
* *VehicleLocationInferenceServiceImpl* - updates inference state based on new real-time results, and enqueues results to the OutputQueueSenderServiceImpl
* *PartitionedInputQueueListenerTask* - subscribes to the real-time queue, looks up the depot of the vehicle recieved, and updates the vehicleLocationService if appropriate
* OutputQueueSenderServiceImpl* - if operating in primary mode, serializes and publishes the inference results to the inference queue
* *NycRawLocationRecord* - represents data needed from real-time bus message
* *NycTestInferredLocationRecord* - represents the data inferred; the result of the process


##### Bundles
Core to the Inference Engine is the concept of a "bundle", the internal data representation of GTFS and other schedule data.  A transit data "bundle" (also called a "Federated Transit Data Bundle" in OneBusAway) consists of a set of serialized Java objects that allow faster access to transit data used in the inference process. Each bundle consists of a "transit graph" (loosely based on GTFS), calendar information about service dates and applicable schedules, and special indices keyed so as to allow fast lookup of specific information used during inference.

###### Bundle Switchover
The Inference Engine is a long lived process, it may run for months at a time, and as such the current schedule data will expire or change with updates (pick changes/updates).  The Inference Engine thus supports dynamically querying the TDM for the active list of bundles, and downloading any new bundles not already cached on disk.  These rules apply to the process of changing bundles:
* Only one bundle can be active at a given time.
* Vehicles' inference state will only be reset if data has changed in the underlying bundle enough to require it.
* When a pick changes, the case above is imagined to possibly be ~100% of vehicles.

###### Bundle Requirements
* We should always have bundles in the TDM that do not overlap in terms of service start/end dates. That is, one (and only one) should be active for any given day across picks.
* The start/end service dates should be the earliest start/latest end dates found across all service IDs in calendar.txt for a given pick.
* If we do have overlapping bundles, they should be updates of the same pick/bundle. The one with the latest "updated" date will be used.
* We should never have holes in bundle date ranges. e.g. we should not allow:
```
Bundle A: 1/1/2011 - 4/3/2011
Bundle B: 4/5/2011 - 7/1/2011
```
* It's important to make sure the TDM start/end service dates match the data in the GTFS / calendar.txt. If they don't, bad things happen. *This is important.*
* Sometimes an agency retroactively changes the end date of a pick prior to a new pick, but after the release of that pick. So:
```
Agency_X releases pick A, with 1/1/2011 - 4/3/2011
...then releases pick A1 with 1/1/2011 - 4/1/2011
...then releases pick B with 4/2/2011 - 7/1/2011
```
* The service date ranges should all be the same across GTFS sets in one bundle, and ideally within an GTFS set. The latter might not be strictly true, but if there's one service date range that extends beyond the other, we should probably warn about that, since it might be a mistake...

###### In-Memory Data Structures
** TODO Class Diagram

###### Multi-agency Requirement
All values that are agency-specific will use the "AgencyAndId" class from OneBusAway in cases where data from different agencies can be mixed together. The "AgencyAndId" class allows the specification (or prefixing) of a value with an agency identifier.

Currently, these agency-specific values are thought to include:

* Stop IDs
* Trip IDs
* Block IDs
* Run IDs
* Route IDs
* Vehicle IDs
* Operator IDs
* DSCs

Transit data bundles can contain data from multiple agencies, and any additions to a bundle are prefixed with an agency ID, as above.  

####### A Note about Stop IDs
Consider agencies Y and Z that share stops 2 and 3.  Instead of creating stops Y_2, Y_3, Z_2 and Z_3, an umbrella agency can be created called X, and these stops can be associated with it.  Thus we end up with X_2 and X_3.  This is accomplished with the GTFS by specifying the defaultAgencyId of X during the bundle build process.

###### Inference Logic
*TODO* pull in this section https://wiki.camsys.com/display/obanyc/Current+Inference+Logic

An outdated data flow diagram of the inference logic:

![pilot inference logic](images/pilot-inference-logic.png)

**TODO** Update this data flow diagram.

###### Data Structures
Using its inference algorithms, the system maintains and keeps up-to-date the following information (passed as an QueuedInferredLocationBean):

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

...which can be used to find: 

* Current phase of bus journey (phase above)
* The trip being served (directly from above)
* The block being served (directly from above)
* The route being served (implied from trip)
* Route direction being served (implied from trip)
* Geographic path to be followed by the vehicle (implied from trip)
* Snapped current location of the bus to its route's path or street geometry (latitude/longitude from above)
* Schedule deviation (with schedule time above, calculated using data in transit graph)
* Bus stops the bus is scheduled to serve in the future, in order (with trip and distance along trip, calculated using data in transit graph)
* For each stop the bus is scheduled to serve:
* Name and geographic location of the stop (from transit graph) 
* Location of the bus relative to the stop, measured in stops away and linear distance along route (with trip and distance along trip, calculated using data in transit graph)

###### Operational Phases
The system assigns one of the following phases to each vehicle:
```
    AT_BASE: Vehicle is at depot.
        This state is assigned forcibly, and based only on the location being strictly within a base's geometry. Trip, block and run inference occur regardless, since in some instances it is important to maintain this information during its departure from the geometry.
    DEADHEAD_BEFORE: Non-revenue travel to the start of a run, typically from the depot.
        This phase is the initial state for inference and will often appear during IE resets. On these occasions, and when sampled states have near zero likelihood, DEADHEAD_BEFORE states without trip, block and run information will appear. These "empty" states are fixed at low likelihood and will arise in situations of ambiguity or error.
    LAYOVER_BEFORE: A pause before a run starts
    IN_PROGRESS: The vehicle is actively serving a block and is located on a road in a trip.
    DEADHEAD_DURING: Non-revenue travel occurring during the course of a run,
        Instances in which this phase occur are:
            Travel between trip segments of a run
            Significant off-trip detour travel
            When an out-of-service DSC is reported during a scheduled revenue portion of a run.
    LAYOVER_DURING: A pause occurring near a layover location and within the course of a run.
    DEADHEAD_AFTER: Non-revenue travel from the end of a run back to the depot.
        This phase only occurs for formally inferred runs.
    UNKNOWN: The vehicle is doing something unexpected.
```

Non-revenue information is inferred from the bundle's run information, and not independent non-revenue objects/information are used or maintained within the bundle.
Specifically, approximations are made regarding the non-revenue travel between trips through the distance between last and first stops of trips, and the departure and arrival times of those stops. These values are computed when required, and used to help determine if a state is in non-revenue travel or not. In particular, the time interval between last and first stops can be used to test if a state's schedule time implies a non-revenue phase. Similarly, the combination of distance and time interval allow the distance-along measure to infer non-revenue status. The distance-along is inherently tied to location for in-progress states, so that locations associated with a distance-along value are revenue travel, and non-revenue travel can be inferred by negation.

**One of the above states will always be assigned to a vehicle.**

![phases time space map](images/phases_time_space_map.png)

###### Bus/Block Space-Time Diagram
This diagram illustrates the relationships between a bus block, trips within that block and driver runs that overlap the block. Time proceeds from left to right on the X axis. Space is collapsed into one distance dimension on the Y axis. Bus trips composing the block are dark blue lines. Driver run segments are the red, green and light blue lines. Grey callouts indicate places where non-GPS data in the Vehicle Location Message is expected to change. Specifically, Driver Login will update the operatorID and runID fields. Changes in DSC will update the destSignCode field.

![Space Time](images/SpaceTime.png)


$$ END IE
#### Front end CIS
Public users interact with onebusaway-nyc using the desktop web page, mobile web page, SMS, SIRI API and DIY sign. These services are encapsulated by three modules: onebusaway-nyc-webapp, onebusaway-nyc-sms-webapp, and onebusaway-nyc-presentation. Significant packages, classes and configuration files are described below.

##### onebusaway-nyc-webapp
This module provides the web application that includes the desktop web page, mobile web page, and SIRI API.

###### Code
* *org.onebusaway.nyc.webapp.actions* - classes for the main entry point for the desktop web application
    * *OneBusAwayNYCActionSupport* - Provides general functionality needed by other actions, notably user and cache breaker information
* *org.onebusaway.nyc.webapp.actions.api* - classes that provide data for various mobile and desktop page calls, mostly related to searching, stop data, and configuration values
    * *AutocompleteAction* - Provides suggestions to the autocomplete UI for searching on the desktop and mobile web pages.
    * *ConfigAction* - Exposes configuration service values to the desktop and mobile web applications.
    * *ReleaseAction* - Provides information about the currently running version of this module.
    * *SearchAction* - Receives search queries from the desktop web page, sends the query to the search service and provides search results.
    * *SearchResultFactoryImpl* - responsible for creating results from api model classes only for actions in this package
    * *StopForIdAction* - Provides information about the requested stop including arrival information.
    * *StopsOnRouteForDirectionAction* - Provides a list of stops for a route and direction displayed on the desktop web page.
    * *StopsWithinBoundsAction* - Provides a list of stops to display on the desktop web page map
* *org.onebusaway.nyc.webapp.actions.api.model* - model classes for above API results
* *org.onebusaway.nyc.webapp.actions.api.siri* - action classes that expose the SIRI API, supporting XML or JSON results based on HTTP Accept header
    * *StopMonitoringAction* - SIRI stop monitoring interface
    * *VehicleMonitoringAction* - SIRI vehicle monitoring interface
* *org.onebusaway.nyc.webapp.actions.m* - action classes for the mobile web interface
    * *ColorStylesheetAction* - dynamically provides css to the mobile page for styling the left side of the stop list
    * *SearchResultFactoryImpl* - responsible for creating results from mobile model classes only for actions in this package
* *org.onebusaway.nyc.webapp.actions.m.model* - model classes for mobile search results
* *org.onebusaway.nyc.webapp.actions.m.wiki*
    * *IndexAction* - action class for providing mobile-specific xwiki content in the mobile web page
* *org.onebusaway.nyc.webapp.actions.sign*
    * *SignAction* - action class providing the DIY sign
* *org.onebusaway.nyc.webapp.actions.wiki*
    * *IndexAction* - action class for providing xwiki content in the desktop web page
* *org.onebusaway.nyc.webapp.actions.wiki.model*
    * *NycWikiPageWrapper* - a model class to represent an xwiki page in Java, used by both the mobile and desktop pages
* *org.onebusaway.nyc.webapp.api* - classes supporting the use of SIRI API keys
    * *ApiKeyInterceptor* - a Struts interceptor that validates the API key and enforces rate limits in calls to the SIRI API.

###### Configuration files
* *application-context-webapp.xml* - General Spring context for this module.
* *data-sources.xml* - Spring data source configuration including Transit Data Service, Config Service, database, geocoded and more.
    * *wktFilterPolygon* - On the geocoder, the area used to filter out results returned from the geocoder, providing more precise control over results displayed to the user
    * *resultBiasingBounds* - On the geocoder, the bounding box sent to geocoders supporting it (Google, for example) as a suggestion of where to search geographically for results.
    * *defaultBounds* - Default value for the bounding box of all service areas.
* *git.properties* - Provides values displayed by ReleaseAction related to the version number and other Git attributes.
* *log4j-stdout.xml, log4j.xml* - Log4j configuration files
* *struts.xml* - Struts configuration file


##### onebusaway-nyc-sms-webapp
provides the SMS web application.

##### onebusaway-nyc-presentation
shared resources used in both onebusaway-nyc-webapp and onebusaway-nyc-sms-webapp, possibly more.

##### onebusaway-nyc-api-webapp
**TODO** forked version of OBA API

##### onebusaway-nyc-transit-data-federation-webapp
**TODO** provide detail

#### Transit Data Manager
Transit Data Manager component consists for four modules 
* onebusaway-nyc-tdm-webapp - Web application serving as a single point for system configuration, transit bundle deployment etc.
* onebusaway-nyc-tdm-adapters - Contains utility and other classes used by TDM web application.
* onebusaway-nyc-tdm-tcip - Contains JAXB models created from TCIP XML standard.
* onebusaway-nyc-tdm-util - A debug utility to help out with service alerts testing.

First two modules are explained in brief detail.
##### onebusaway-nyc-tdm-webapp
This module contains classes that serve requests made to TDM web application. It offers web services for providing transit data such as vehicle pullout information, bundle data, crew assignments etc. Inference engine uses data provided by this module to come up with vehicle inference information. 

The key classes/services are described below.

* *CrewResource* - Web service resource that provides crew assignment data. The data is returned as JSON. 
* *DepotResource* - Web service resource that provides list of depots and vehicle assignments for a depot. The data is returned as JSON.
* *DscResource* - Web service resource that provides destination sign code data. The data is returned as JSON.
* *RouteResource* - Web service resource for querying routes, specifically route to destination sign code. The data is returned as JSON.
* *VehiclePipoResource* - Web service resource that provides vehicle pull out data. The data is returned as JSON.
* *QrCodeGeneratorResource* - Web service resource to generate QR code for a given stop or a list of stops. 
* *BundleServiceResource* - Web service resource that provides bundle data such as list of bundles that can be potentially deployed, bundle files for a particular bundle etc.
* *ConfigResource* - Web service resource to persist and retrieve configuration values on TDM. The configuration values are stored in a XML file on TDM.  
* *DeployResource* - Web service resource to deploy configuration files staged in S3 to appropriate places on the TDM server
* *KeysResource* - Web service resource for API key operations such as create, update and delete API keys in the system
* *CrewAssignmentDataProviderService* - Service used by CrewResource to return crew data. It reads and parses data from the input files uploaded by transit agency.
* *DepotDataProviderService* - Service used by DepotResource to return depot data. It reads and parses data from the input files uploaded by transit agency.
* *VehiclePullInOutDataProviderService* - Service used by VehiclePipoResource to return vehicle pullout data. It reads and parses data from the input files uploaded by transit agency.
* *VehiclePullInOutService* - Provides a list of active vehicle pullouts to VehiclePipoResource.
* *GoogleChartBarcodeGenerator* - Generates QR Codes using the Google Charts Infographics service.
* *BundleDeployer* - Deploys bundles to TDM. 
* *SystemLogResource* - Web service resource to provide logging messages to other components of the system. It writes the log messages to obanyc_systemlog table.
* *SpearDataPersistenceService* - Persists depot data service that links buses to depots.. This service is used by a cron job to persist this data every day.
* *UTSDataPersistenceService* - Persists data such as vehicle pullout data and crew assignment data uploaded by transit agency. This service is used by a cron job to persist this data every day.
* *ServiceAlertsResource* - Web service resource that lists service alerts of the system.

##### onebusaway-nyc-tdm-adapters
This module contains services required by TDM web application to return data in the required format. It mostly contains classes that perform data conversion. The data is uploaded as Comma Seperated Value (CSV) files by the transit agency which is converted into TCIP format. The data in TCIP format is then converted into the required output format. It also contains utility classes used by TDM web application.

The key classes/services are described below.

* *CrewAssignsInputConverter* - Parses crew assignment CSV input files uploaded by the transit agency into  custom objects that can be used for TCIP conversion.
* *BusDepotAssignsInputConverter* - Parses depot assignment XML input files uploaded by the transit agency into custom objects that can be used for TCIP conversion.
* *VehicleAssignsInputConverter* - Parses vehicle pullout CSV input files uploaded by the transit agency into  custom objects that can be used for TCIP conversion.
* *MtaDepotMapToTcipAssignmentConverter* - Converts depot data provided by transit agency to TCIP format. The TCIP classes are generated in onebusaway-nyc-tcip-api module.
* *MtaUtsToTcipAssignmentConverter* - Converts UTS crew data provided by transit agency to TCIP format. The TCIP classes are generated in onebusaway-nyc-tcip-api module.
* *MtaUtsToTcipVehicleAssignmentConverter* - Converts UTS vehicle pullout data provided by transit agency to TCIP format. The TCIP classes are generated in onebusaway-nyc-tcip-api module.
* *OperatorAssignmentFromTcip* - Converts TCIP operator assignments to JSON model operator assignments. The converted JSON model objects are serialized to get response JSON.
* *PullInOutFromTcip* - Converts TCIP vehicle pullout data to JSON model vehicle pullout objects. The converted JSON model objects are serialized to get response JSON.
* *SignMessageFromTcip* - Converts TCIP destination code sign data to JSON model destination sign code objects. The converted JSON model objects are serialized to get response JSON.
* *VehicleFromTcip* - Converts TCIP vehicle object to JSON model vehicle object. 
* *SiriServicePersister* - Persists service alerts fed to the system in obanyc_servicealert_subscription table.


#### Reporting Archive
The reporting and archive component exists in a single module onebusaway-nyc-report-archive.  It contains classes for:
* listening to the real-time and inference queues
* archiving real-time and inference data
* exposing the operational API
* exposing the historical API
* monitoring the emergency bus flag status and making notification on a change in status

Below are some of the key classes of the onebusaway-nyc-report-archive module:
* *CcLocationReportRecord* - Model entity that stores vehicle real time data. Maps to obanyc_cclocationreport table. 
* *ArchivedInferredLocationRecord* - Model entity that stores vehicle inference data. Maps to obanyc_inferredlocation table.
* *CcAndInferredLocationRecord* - Model entity that stores vehicle's last known location. It is a combination of real time and inferred data. Maps to obanyc_last_known_vehicle table.
* *ArchivingInputQueueListenerTask* - Queue listener that picks up real time data from the queue and processes it.
* *ArchivingInferenceQueueListenerTask* - Queue listener that picks up inference data from the queue and processes it.
* *HistoricalRecordsDao* - Retrieves historical records from the database. This service is used by historical operational API to fetch historical records.
* *NycQueuedInferredLocationDao* - Saves inference records and retrieves vehicle last known location records. This service is used by Operational API to report vehicle last known location.
* *EmergencyStatusNotificationService* - Processes incoming bus records from the real time queue and sends notification to amazon sns service if a bus is reporting emergency.
* *ArchiveBundleManagementServiceImpl* - Archive specific version of BundleManagementService; needs to be timezone aware.  
* *HistoricalRecordsResource* - Web service resource for historical operational API. Provides methods that serve requests for fetching historical records.
* *LastKnownLocationResource* - Web service resource for operational API. Provides methods that serve requests for fetching vehicle last known location records.


#### Admin
The admin component exists in a single module onebusaway-nyc-admin-webapp.  It contains classes and services for various admin utilities such as User Management, Vehicle Status Monitoring, Bundle Building etc.

Below are some of the key classes of the onebusaway-nyc-admin-webapp module:

* *BarcodeService* - Gets QR Code images from the remote server. Used by QR Code generation utility.
* *BundleRequestService* - Provides methods related to bundle building such as validating a bundle, building a bundle etc. Makes request to a remote web resource to validate and build a bundle. Used by bundle building utility.
* *EmailService* - Sends email to configured email address after bundle building process is complete. Used by bundle building utility.
* *ParametersService* - Saves configuration parameters on TDM server. Retrieves configuration parameters to display on Configuration Parameters application. Used by Configuration Parameters utility.
* *BarcodeService* - Gets QR Code images from the remote server. Used by QR Code generation utility.
* *UserManagementService* - Performs read, write and update operations on users of the system. Used by User Management utility.
* *VehicleStatusService* - Builds vehicle status data by retrieving vehicle pullout data from TDM and last known location data from archiver. Used by Vehicle Status Display utility.
* *BarcodeResource* - Server resource used by QR code generation UI to generate QR codes.
* *ConfigResource* - Server resource used by configuration parameters UI to persist and retrieve configuration parameters.
* *UserResource* - Server resource used by user management UI to get user details.
* *BundleBuildingService* - Provides methods to download and build bundles from Amazon S3.
* *BundleValidationService* - Provides methods to verify bundle before it is built.
* *BuildResource* - Server resource used by bundle building UI to request bundle building.
* *BundleResource* - Server resource used by bundle building UI to request bundle deployment on the TDM.
* *ValidateResource* - Server resource used by bundle building UI to request bundle validation before building.
* *BuildRemoteResource* - Server resource used by bundle building UI to request bundle building. This is a remote resource which is instantiated when remote AWS instance is fired up. Local bundle resource makes a build request to this remote resource for cost savings. 
* *PingRemoteResource* - Ping endpoint on remote server.  Confirms a host is available.
* *ValidateRemoteResource* - Server resource used by bundle building UI to request bundle validation. This is a remote resource which is instantiated when remote AWS instance is fired up. Local bundle resource makes a validate request to this remote resource for cost savings. 


### Configurable Values
Onebusaway-NYC system provides various configuration points that can be set with custom values. These configuration points exist in external configuration files, application contexts as well as Java code. The [Configurable Values](https://github.com/camsys/onebusaway-nyc/wiki/Configurable Values) provides a list of configuration values along with a brief description about them.


## Database
Onebusaway-NYC system uses MySQL database hosted on Amazon's Relational Database Service (RDS) to persist data fetched from the queues. The database consists of a master database which supports both read and write operations as well as read replica which is kept in sync with the master. The read replica does not support write operation. There are two types of databases which differ in terms of information they store. These databases along with the tables are described in the [Database Schema](https://github.com/camsys/onebusaway-nyc/wiki/Database-Schema) page.  
  
## User Interfaces

Onebusaway-NYC System has two major types of users: 
* a "general" user is a bus rider who uses the system for tracking buses in real time; and 
* a "super"  user such as admin or operator who has administrative privileges. This user works with "admin" section of the system for user management, bundle building, vehicle status etc. 

This section describes each of these user interfaces with screen shots wherever appropriate. 

### General user interfaces

The general user interfaces used by bus riders are described in detail in the [General User Interface](https://github.com/camsys/onebusaway-nyc/wiki/General-User-Interface) page.   

### Admin user interfaces  

The admin user interfaces used by admin users such as "admin" and "operator" are described in detail in the [Admin User Interface](https://github.com/camsys/onebusaway-nyc/wiki/Admin-User-Interface) page.

### Debug user interfaces

The inference engine contains some debug screens for developers and administrators.  More detail is provided in the [Debug User Interface](https://github.com/camsys/onebusaway-nyc/wiki/Debug-User-Interface) page.