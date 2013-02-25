## Overview

This document describes new software developed for the Onebusaway-NYC System. It provides design and architecture details of the system. It does not cover COTS (whether or not tailored and configured), or previously written and documented code.  

## Architecture

This section describes architecture of the system. 

![System Architecture](images/architecture-diagram-800.png)  

The components outlined by the diagram above are described briefly below.

### Queue Server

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

### [Transit data manager](https://github.com/camsys/onebusaway-nyc/wiki/Transit-Data-Manager)

Transit Data Manager contains configuration information for the entire system, and serves as a gateway between external data and the OBA system.  This includes things like schedule data, service alerts, crew and depot information, etc. It also provides APIs to query vehicle data. [Interface Design Document](https://github.com/camsys/onebusaway-nyc/wiki/Interface-Design) describes these APIs in detail

### [Report/archive](https://github.com/camsys/onebusaway-nyc/wiki/Archive-Component)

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

[Queue Infrastrucutre](https://github.com/camsys/onebusaway-nyc/wiki/Queue)

[Inference Engine](https://github.com/camsys/onebusaway-nyc/wiki/Inference-Engine)

[Front End](https://github.com/camsys/onebusaway-nyc/wiki/Front-End)


#### Reporting Archive
The reporting and archive component exists in a single module onebusaway-nyc-report-archive.  It contains classes for:
* listening to the real-time and inference queues
* [archiving real-time and inference data](https://github.com/camsys/onebusaway-nyc/wiki/Archive+Component/)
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

##### Transit Data Bundle Utility: S3 Bucket Layout

The Transit Data Bundle Utility uses S3 as a file server, and expects the following conventions to be observed:


    / - Root of the bucket
        <pick_name>/
            gtfs_latest/
                google_acta.zip - GTFS for A City Transit Agency
                GTFS_another_cta.zip - GTFS for another City Transit Agency
            stif_latest/ - (optional: see note below)
                stifs_acta.zip - STIF files for A City Transit Agency
            config/
                tripToDSCMap.txt - the file assigning DSCs to subway shuttle runs, which have trips already (optional)
            builds/
                <pick_name>_r<data_release>_b<build_num>/ 
                    <pick_name>_r<data_release>_b<build_num>.tar.gz - Built and packaged bundles placed here
                    outputs/
                        All output logs and CSV statistics will be placed at this level.
                    inputs/ - The input data as downloaded as the first step in the bundle building process, archived for posterity

<b>A word on STIF files:</b>  STIF is a proprietary file format used by the MTA that contains additional schedule information not present in the GTFS.  It can be safely ignored.

##### Transit Data Bundle Utility: Output Files

###### Summary Output File

<b>Filename: summary.txt</b>

<b>Contents:</b>

    Number of lines for each file below, except the header line
        For DSC Statistics file, number of lines with distinct route_ids greater than one.
    Task Status: success or failure

<b>Example:</b>

    Task Status
    ===========
    Trips With Null DSCs: OK
    GTFS trips not matched to STIF: OK
    STIF trips not matched to GTFS: OK
    STIF trip layer entries with no DSC or no Sign Code Route: FAIL
    DSC Statistics: OK
    STIF trips without pullout: OK
    Non-pullin stif movement with no next movement/trip "cliffhangers": OK
    Two trips on same run with same start time: OK
    Route IDs (from GTFS routes.txt) with no trips: OK
    STIF Task log: OK
    
    Status
    ======
    Trips With Null DSCs: 0
    Total DSCs: 45
    DSCs with more than one route ID: 0
    GTFS trips not matched to STIF: 0
    STIF trips not matched to GTFS: 0
    STIF trip layer entries with no DSC or no Sign Code Route: 0
    STIF trips without pullout: 0
    Non-pullin stif movement with no next movement/trip "cliffhangers": 0
    Two trips on same run with same start time: 0
    Route IDs (from GTFS routes.txt) with no trips: 0
    

###### Trips with null DSCs

<b>Filename: trips_with_null_dscs.csv</b>

<b>Columns:</b>

    Trip ID From GTFS
    ID info for trip layer in STIF

<b>Example:</b>

    gtfs_trip_id, stif_trip, stif_filename, stif_trip_record_line_num
    MTA NYCT_20120108EE_079800_S78_0379_S7484_705, "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22

###### DSC Statistics

<b>Filename: dsc_statistics.csv</b>

<b>Columns:</b>

    Number trips in STIF with DSC
    Number distinct Route IDs in GTFS trips associated with DSC

<b>Example:</b>

    dsc, number_of_trips_in_stif, number_of_distinct_route_ids_in_gtfs
    4630, 44561, 1
    4631, 44561, 1

###### GTFS trips not matched to STIF

<b>Filename: gtfs_trips_with_no_stif_match.csv</b>

<b>Columns:</b>

    GTFS Trip id
    What tuple was searched for in STIF?

<b>Example:</b>

    gtfs_trip_id, stif_trip
    MTA NYCT_20120108EE_079800_S78_0379_S7484_705, "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)"

###### STIF trips not matched to GTFS

<b>Filename: stif_trips_with_no_gtfs_match.csv</b>

<b>Columns:</b>

    ID info for trip layer in STIF 
    What id/tuple was searched for in GTFS

<b>Example:</b>

    stif_trip, stif_filename, stif_trip_record_line_num
    "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22

###### STIF trip layer entries with no DSC or no Sign Code Route

<b>Filename: stif_trip_layers_with_missing_route.csv</b>

<b>Columns:</b>

    ID info for trip layer in STIF 
    What is missing - DSC or sign code route

<b>Example:</b>

    stif_trip, stif_filename, stif_trip_record_line_num, missing_field
    "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22, DSC
    "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22, SIGN CODE ROUTE


###### STIF trips without pullout

<b>Filename: stif_trips_without_pullout.csv</b>

<b>Columns:</b>

    ID info for trip layer in STIF 
    corresponding GTFS trip id
    synthesized block id (note example synthesized block ID below is not necessarily representative of what we're actually using. 

<b>Example:</b>

    stif_trip, stif_filename, stif_trip_record_line_num, gtfs_trip_id, synthesized_block_id
    "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22, MTA NYCT_20120108EE_079800_S78_0379_S7484_705, MTA NYCT_20110904EE_01_333333_MISC_3333_orphan

###### Route IDs (from GTFS routes.txt) with no trips

<b>Filename: route_ids_with_no_trips.csv</b>

<b>Columns:</b>

    Agency ID
    Route ID

<b>Example:</b>

    agency_id, route_id
    MTA NYCT, B63

###### Two trips on same run with same start time

<b>Filename: trips_with_duplicate_run_and_start_time.csv</b>

<b>Columns:</b>

    (for both trips) ID info for trip layer in STIF 

<b>Example:</b>

    stif_trip1, stif_filename1, stif_trip_record_line_num1, stif_trip2, stif_filename2, stif_trip_record_line_num2
    "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22, "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22

###### Non-pullin STIF movement with no next movement/trip--"cliffhangers"

<b>Filename: non_pullin_without_next_movement.csv</b>

<b>Columns:</b>

    ID info for trip layer in STIF

<b>Example:</b>

    stif_trip, stif_filename, stif_trip_record_line_num
    "TripIdentifier(MISC,05:15:00 or 31500,06:39:00 or 39900,905019,MISC-419)", non_holiday/stif.m_0001__.212001.sat, 22


###### GTFS-STIF Matched Trips Log

<b>Filename: matched_trips_gtfs_stif.csv</b>

<b>Columns:<b>

    agency_id
    service ID
    block ID
    trip ID
    DSC
    first stop ID
    first stop time
    last stop ID
    last stop time
    run ID (run route - run number)
    relief run ID (run route - run number)
    recovery time
    trip is last in block?
    trip is first in block?
    sign code route from STIF
    route ID from GTFS

<b>Example:</b>

    blockId,tripId,dsc,firstStop,firstStopTime,lastStop,lastStopTime,runId,reliefRunId,recoveryTime,firstInSeq,lastInSeq,signCodeRoute,gtfsRouteId
    MTA NYCT_20120408CC_CH_53700_X0109-712_1,20120408CC_091500_X17_0312_X0109_712,7170,202910,54900,904045,62400,X0109-712,null,13,false,false,X17C,X17C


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