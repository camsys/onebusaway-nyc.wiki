## Overview

This document describes new software developed for the Bus CIS System. It provides design and architecture details of the system. It does not cover COTS (whether or not tailored and configured), or previously written and documented code.  

## Architecture

This section describes the architecture of Bus Time system. It briefly describes all the components of the system.

![System Architecture](images/architecture-diagram-800.png)  

## Database
Bustime system uses MySQL database hosted on Amazon's Relational Database Service (RDS) to persist data fetched from the queues. The database consists of a master database which supports both read and write operations as well as read replica which is kept in sync with the master. The read replica does not support write operation. There are two types of databases which differ in terms of information they store. These databases along with the tables are described [here](https://github.com/camsys/onebusaway-nyc/wiki/Database-Schema).  
  
## User Interfaces

Bus CIS System has two major types of users: 
* a "general" user which is a bus rider who uses the system for tracking buses in real time; and 
* a "super"  user such as admin or operator who has administrative privileges and uses "admin" section of the system for user management, bundle building, vehicle status etc. 

This section describes each of these user interfaces with screen shots wherever appropriate. 

### General user interfaces

The general user interfaces used by bus riders are described in detail [here](https://github.com/camsys/onebusaway-nyc/wiki/General-User-Interface).   

### Admin user interfaces  

The admin user interfaces used by admin users such as "admin" and "operator" are described in detail [here](https://github.com/camsys/onebusaway-nyc/wiki/Admin-User-Interface).