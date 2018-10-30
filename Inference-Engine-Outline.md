# Current Inference Engine Operations
A high level description of the variables (state) that are being estimated, the measurements (signals) used to estimate the state, how those signals relate to the state, and how the estimated state is modeled. 

## The Estimated Variables
The primary purpose of the IE is to determine which block each vehicle is servicing.

## The Measurements (Signals)

### Destination Sign Code 
Use the DSC to determine if the particle is a good estimate of the state. [Code Here](https://github.com/camsys/onebusaway-nyc/blob/831218fe100eaaadc99596ea1c02adca977530a1/onebusaway-nyc-vehicle-tracking/src/main/java/org/onebusaway/nyc/vehicle_tracking/impl/inference/likelihood/DscLikelihood.java)



## Modeling the change in estimated variables over time

# Potential Enhancements 
## Potential new Signals
## Automated Particle Weighting
Are the current weight assignments optimal? Can they be improved with an automated process.




