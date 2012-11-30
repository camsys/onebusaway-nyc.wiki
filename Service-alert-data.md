A service alert is a scheduled or unplanned interruption in service, such as a detour on a bus route due to a traffic collision.  Service alert data is provided in SIRI-SX XML as shown below.

SIRI is a large and complex standard described [[here|http://www.kizoom.com/standards/siri/]]

Service Alert Data is queried for on a scheduled interval via a webservice call.  The results of the call are expected to resemble the example below.

    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <Siri xmlns:ns2="http://www.ifopt.org.uk/acsb" xmlns="http://www.siri.org.uk/siri" xmlns:ns4="http://datex2.eu/schema/1_0/1_0" xmlns:ns3="http://www.ifopt.org.uk/ifopt">
        <ServiceDelivery>
            <ResponseTimestamp>2011-11-18T09:36:47.160-05:00</ResponseTimestamp>
            <SituationExchangeDelivery>
                <!-- Required again here, should be same as above -->
                <ResponseTimestamp>2011-11-18T09:36:47.160-05:00</ResponseTimestamp>
    
                <Status>true</Status>
                <Situations>
                    <PtSituationElement>
                        <!-- Should provide, but optional, only if you have it -->
                        <CreationTime>2011-11-18T10:03:16.597-05:00</CreationTime>
    
                        <SituationNumber>MTA NYCT_56754</SituationNumber>
    
                        <!-- Omit PublicationWindow if no child elements. -->
                        <PublicationWindow>
                            <!-- omit StartTime element entirely if there is no start time -->
                            <StartTime>2011-10-25T20:00:00-04:00</StartTime>
                            <!-- omit EndTime element entirely if there is no end time -->
                            <EndTime>2011-11-25T18:59:00-05:00</EndTime>
                        </PublicationWindow>
    
                        <Summary xml:lang="EN">X27, X28, X37 and X38 temporary bus stop change due a demonstration</Summary>
                        <Description xml:lang="EN">Until further notice Brooklyn bound buses will not make the stop at the near side of Cedar St due to police barricades and will now make the stop at the far side of Cedar St. Please allow additional travel time.</Description>
    
                        <!-- Flag indicating whether the work is planned or not.  true or false. -->
                        <Planned>true</Planned>
    
                        <!-- For items coming from the MTA GMS (i.e. not ATIS), the textual reason. -->
                        <ReasonName>Service Change</ReasonName>
    
                        <!-- Required by SIRI spec, hardcode for now. -->
                        <Source>
                            <SourceType>directReport</SourceType>
                        </Source>
    
                        <!-- This alert/situation affects a number of routes, but only in a single direction -->
                        <Affects>
                            <VehicleJourneys>
                                <AffectedVehicleJourney>
                                    <!-- prefix route IDs with "MTA NYCT_".  For now, for Staten Island, strip "-LTD" from any limited routes. -->
                                    <LineRef>MTA NYCT_X27</LineRef>
                                    <Direction>
                                        <DirectionRef>1</DirectionRef>
                                    </Direction>
                                </AffectedVehicleJourney>
                                <AffectedVehicleJourney>
                                    <LineRef>MTA NYCT_X28</LineRef>
                                    <Direction>
                                        <DirectionRef>1</DirectionRef>
                                    </Direction>
                                </AffectedVehicleJourney>
                                <AffectedVehicleJourney>
                                    <LineRef>MTA NYCT_X37</LineRef>
                                    <Direction>
                                        <DirectionRef>1</DirectionRef>
                                    </Direction>
                                </AffectedVehicleJourney>
                                <AffectedVehicleJourney>
                                    <LineRef>MTA NYCT_X38</LineRef>
                                    <Direction>
                                        <DirectionRef>1</DirectionRef>
                                    </Direction>
                                </AffectedVehicleJourney>
                            </VehicleJourneys>
                        </Affects>
                        <Consequences>
                            <Consequence>
                                <Condition>altered</Condition>
                                <Severity>undefined</Condition>
                            </Consequence>
                        </Consequences>
                    </PtSituationElement>
                    <PtSituationElement>
                        <SituationNumber>MTA NYCT_56755</SituationNumber>
                        <PublicationWindow>
                            <StartTime>2011-11-07T19:00:00-05:00</StartTime>
                        </PublicationWindow>
                        <Summary xml:lang="EN">S79 buses detoured due to road work</Summary>
                        <Description xml:lang="EN">Buses are being detoured from Hylan Blvd between Midland Av and Steuben St</Description>
    
                        <!-- This alert/situation one route, but in both directions -->
                        <Affects>
                            <VehicleJourneys>
                                <AffectedVehicleJourney>
                                    <LineRef>MTA NYCT_S79</LineRef>
                                    <Direction>
                                        <DirectionRef>1</DirectionRef>
                                    </Direction>
                                </AffectedVehicleJourney>
                                <AffectedVehicleJourney>
                                    <LineRef>MTA NYCT_S79</LineRef>
                                    <Direction>
                                        <DirectionRef>0</DirectionRef>
                                    </Direction>
                                </AffectedVehicleJourney>
                            </VehicleJourneys>
                        </Affects>
                        <Consequences>
                            <Consequence>
                                <Condition>altered</Condition>
                            </Consequence>
                        </Consequences>
                    </PtSituationElement>
                </Situations>
            </SituationExchangeDelivery>
        </ServiceDelivery>
    </Siri>