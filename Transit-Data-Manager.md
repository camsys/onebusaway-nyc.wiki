# Purpose
The Transit Data Manager is the administrative and configuration center for all components. Its main task is to accept all data inputs (save for the Bus Location Data), post-process them as necessary to open formats where appropriate, and make them available to other components.

The TDM has several areas of responsibility:
* Administrative API
* Internal API
* Bundle building
* Configuration
* Service Alert Persistence

These are accessible via APIs described [here](https://github.com/camsys/onebusaway-nyc/wiki/Interface-Design).