## Overview

This document describes new software developed for the BusCIS System. It provides design and architecture details of the system. It does not cover COTS (whether or not tailored and configured), or previously written and documented code.  

## Architecture

## Design

## Database
Bustime system uses MySQL database hosted on Amazon's Relational Database Service (RDS) to persist data fetched from the queues. The database consists of a master database which supports both read and write operations as well as read replica which is kept in sync with the master. The read replica does not support write operation. There are two types of databases which differ in terms of information they store. These databases along with the tables are described [here](https://github.com/camsys/onebusaway-nyc/wiki/Database-Schema).  
  
## User Interfaces

