# Setup
The local-ie-testing profile exists on the onebusaway-nyc-vehicle-tracking-webapp for debugging purposes, it allows a local bundle to be loaded and run through a debugger.  Note that bundles may require large amounts of RAM to load properly, which may in-turn require a 64-bit O/S to address.

The best examples of debugging exist in the integration tests, and the bundles and [traces provided by the integration tests](https://github.com/camsys/onebusaway-nyc/tree/master/onebusaway-nyc-integration-tests/src/integration-test/resources/traces).  Complete information on how to create a trace for debugging and testing the Inference Engine can be found on the [Inference Engine Traces](Inference Engine Traces) page.

## Configuring Inference Engine
1. Get a fresh copy of onebusaway-nyc
    <pre>user@ubuntu:~src$ git clone git@github:camsys/onebusaway-nyc.git</pre>
1. From Package Explorer, right-click, choose Import -> Maven -> Existing project and choose ~/src/onebusaway-nyc
1. After the import and initial build complete, right-click on onebusaway-nyc-integration-tests, choose Run As, Run Configuration, double click Maven Build, set base directory to be ~/src/onebusaway-nyc/onebusaway-nyc-integration-tests, and Goals: "pre-integration-test", and select run
1. The console should indicate bundles are building.  This will take some time
1. Copy the built bundles to the location the vehicle-tracking-webapp expects them:
    <pre>sudo mkdir -r /var/lib/obanyc/oba-bundle && sudo chown dev:dev /var/lib/obanyc/oba-bundle && cp -r ~/src/onebusaway-nyc/onebusaway-nyc-integration-tests/target/transit-data-bundle/* /var/lib/obanyc/oba-bundle/</pre>
1. Right-click on onebusaway-nyc-vehicle-tracking-webapp, select Maven, and add the profile "local-ie-testing", click apply
1. (This assumes tomcat-eclipse integration)  Open the properties and then launch configuration of Tomcat.  Add the following to the arguments:
    <pre>-Dorg.onebusaway.webapp.port=8080 -Dorg.onebusaway.transit_data_federation_webapp.port=8080 -Xmx6096m -XX:MaxPermSize=256m</pre>
1. Right-click on onebusaway-nyc-vehicle-tracking-webapp, select Run-as, Run On Server 

> The `local-ie-testing` profile expects the bundle to be at `/var/lib/obanyc/oba-vtw-bundle`.

## Running SIRI Integrations Tests

**Skip this section if you are running a typical integration test.**  SIRI tests introduce a dependency on the NYC webapp.

1. Edit to onebusaway-nyc-webapp/src/main/resources/org/onebusaway/nyc/webapp/application-context-webapp.xml, changing the create api key value from OBANYC to TEST
    <pre>property name="key" value="TEST"</pre>
1. Right-click on onebusaway-nyc-webapp, select Maven, and add the profile "local-ie", click apply.
1. Right-click on onebusaway-nyc-webapp, select Run-as, Run On Server.


## Loading a Trace
1. Browse to http://localhost:8080/onebusway-nyc-vehicle-tracking-webapp
1. Click Bundle Status
1. Select 2012September_Bronx_r10_b03 from the bundle drop down list and click "Change Bundle..."
1. Browse back to http://localhost:8080/onebusway-nyc-vehicle-tracking-webapp
1. Select Vehicle Simulator
1. Select Browse and choose ~/src/onebusaway-nyc/onebusaway-nyc-integration-tests/src/integration-test/resources/traces/324-deadhead-labeled.csv
1. Click submit
1. Click map to view the trace.  Click refresh if trace is not complete

### Map Legend

<table>
  <tr>
    <th>Symbol</th><th>Meaning</th>
  </tr>
  <tr>
<td><b>Green peg</b></td><td>In Progress</td>
  </tr>
  <tr>
<td><b>Red peg</b></td><td> Deadhead</td>
  </tr>
  <tr>
<td><b>Blue peg</b></td><td> Layover</td>
  </tr>
  <tr>
<td><b>Grey with orange dot</b></td><td>  In service DSC but inference not in progress</td>
  </tr>
</table>
## Using Vehicle Simulator
1. Click Back...
1. Click records
1. Select a record, then select a logP link.  This contains the internal state for the highest probabililty particle.  Most tweaks to the inference engine go off this page versus the values of the competing particles.
