# Archiver
The archiver's main responsibility is archiving both real time and inference messages.  Additionally:

- The archiver picks up messages on both the Real-Time Queue and the Inference Queue.
- The archiver queries the TDS for some additional records
- The archiver does a minimal amount of data manipulation and, using Hibernate, inserts location and inference messages into their respective databases.
- The archiver hosts an Internal Operational Developer API to the most recent vehicle locations.

## Real-Time and Inference Archiving
`Import info from Confluence`

## TDM Data Archiving

- Crew assignment, depot assignment, and vehicle pullout data archived daily at 4am (this is when the last updated values for the previous day come through)
- Bundle are archived by convention on S3
- DSC data is not archived (original requirement was waived)