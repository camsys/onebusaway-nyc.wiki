# Archiver
The archiver's main responsibility is archiving both real time and inference messages.  Additionally:

- The archiver picks up messages on both the Real-Time Queue and the Inference Queue.
- The archiver queries the TDS for some additional records
- The archiver does a minimal amount of data manipulation and, using Hibernate, inserts location and inference messages into their respective databases.
- The archiver hosts an Internal Operational Developer API to the most recent vehicle locations.

## Real-Time and Inference Archiving
`Import info from Confluence`
## TDM Data Archiving
`Import info from Confluence`