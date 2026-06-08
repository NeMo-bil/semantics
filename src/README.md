# NeMo.bil Ontology
[Link to YAML](https://github.com/NeMo-bil/model/blob/Vehicle/model/openapi.yaml)  
[Swagger Portal](https://editor.swagger.io/)


## Terms and Definitions

### Trip  
**required**  
- id : urn:ngsi-ld:Trip:16ea1c5c-5aa6-11e3-8244-4b82063ca31c (Unique identifier of the trip)
- type : example: Trip
NGSI Entity type. It has to be Trip

**optional**
 - user
   - coinsides with attribute "id" of user
 - vehicle
   - Vehicle used to fulfill the trip
   - x-ngsi	{"type":"Relationship"}
   - example: urn:ngsi-ld:Vehicle:21ea1c5c-5aa6-11e3-8244-4b82063ca31c
 - pickupLocation : 
   - type : Place
 - dropoffLocation : 
   - type : Place
 - pickupTime : 
   - example: 2025-02-02T10:18:16Z 
   - Planned time of user pickup
 - targetTime
   - Planned time of user dropoff
 - costs
   - example: 1.5
   - Cost of the trip
 - carpoolInformation
   - type: CarpoolInformation
 - skills
   - Required vehicle features. eg wheelchair capabilities
   - type: Vec(Skill)
 - requestedAdults
   - example : 1
   - Amount of adults to be transported
 - requestedChilds (not a typo)
   - example : 1
   - Amount of children to be transported
 - luggage
   - example : 1
   - Amount of large luggage pieces to be transported
 - personalPreferences
   - type: customer preferences
 - status
   - example: Started
   - Status of the trip
   - [ Unplanned, Planned, Started, Canceled, Rejected, Performed ]
 - payment
   - payment information of the trip
   - [ Permitted, Denied ]
 - expectedEnergyRequired
   - example: 10
   - Expected energy consumption of the trip
 - expectedDrivingTime (measurement unclear)
   - example: 15
   - Expected driving time of the trip
 - expectedDistance (measurement unclear)
   - example: 100
   - Expected distance of the trip


### TripRequest
**required** 
- id (see above)
- type 
  - example: TripRequest
  - NGSI Entity type. It has to be TripRequest
**optional**
- user (see above)
- startLocation
  - type: Place
- targetLocation
  - type: Place
- targetTime
  - example: 2025-02-02T10:18:16Z
  - Requested time of user drop off
- pickupTime
  - Requested time of user pickup
- skills (see above)
- requestedAdults (see above)
- requestedChilds (see above)
- luggage (see above)
- personalPreferences (see above)
- vehicle
- priority


### Customer Preferences
- allowCarpooling 
  - type : boolean
  - User allows car pooling on the trip
- toleratedDelayBefore 
  - type : int
  - Amount of allowed difference in the pickup time
- toleratedDelayAfter
  - type : int
  - Amount of allowed difference in the drop off time


### User
**required**
- id
  - type : urn (see above)
- type
  - NGSI Entity type. It has to be User
**optional**
- surname
  - type : string
  - user surname

### TripProposal
**required**
- id (see above)
**optional**
- request
  - type : string
  - The request that resulted in this proposal
- user
- pickupLocation
- dropoffLocation
- pickupTime
- targetTime
- costs
- proposalRealeaseTime
  - eg : 2025-02-02T10:18:16Z
  - Time when the proposal is invalidated

### Skill
**required**
- id
  - Identifier of the skill
- type
  - NGSI Entity type. It has to be Skill
**optional**
- name
  - type : string
  - Name of the skill
  - example: Wheelchair
  - nullable: true

### Cab

inherit from vehicle
additional props:
- passengerInformation
  - type : string
  - Information to be displayed in the vehicle display
- doorLock
  - enum: Locked, Unlocked
  - State of the vehicles door locks

### Pro
- pressureHydrogen
- inherit from vehicle. additional info:
  - type : float
  - Pressure in the hydrogen system
- concentrationHydrogen
  - type : float
  - Concentration of hydrogen in the vehicle
- massFlowhydrogen
  - typed : float
  - Mass flow of hydrogen into the fuel cell

### Vehicle
**required**
- id
  - Unique identifier of the entity
  - NGSI Entity type. It has to be Vehicle or overridden by a subtype
- type
  - enum : Vehicle, Cab, Pro 
**oprtional**
- shortID 
  - Identifier to be used in vehicle to vehicle communication.
- location
  - type : Place
- licensePlate
  - License plate of the vehicle
- nextStopLocation
  - type : Place
- nextStopArrival
  - Planned time of arrival at next stop
- vehicleScheduleGuid (not a Typo)
  - ID of the Vehicle Schedule Entry
- state of Schedule
  - enum : Running, StartSchedule, EndSchedule
- batteryLevel
  - type : float
  - Current level of the battery
- fuelLevel
  - type : float
  - Current level of the fuel tank
- remainingRange
  - type : float
  - Remaining range in respect with the current consumption rate
- consumption
  - type : float
  - Current consumption rate
- consumedEnergy
  - type : float
  - Ongoing counter representing the energy consumed by the vehicle
- state
  - enum: Idle, Konvoi, Accident, TrafficJam 
  - General state of the vehicle
- bearing
  - type : float
  - Current heading of the vehicle relative to north
- speed
  - type : float
  - current speed of the vehicle
- acceleration
  - type vec(float)
  - The vehicles acceleration in the dimensions x,y,(z)
- deviation
  - type : float
  - Deviation of the time plan. Positive value represents time to spare
- chargingPower
  - type : float
  - Current power being charged into the vehicle
- chargedEnergy
  - type : float
  - Ongoing counter representing the energy charged into the vehicle
- mileageFromOdometer
  - type : int
  - Current mileage as measured by the vehicle
- chainedVehicles
  - type : int
  - amount of vehicles currently chained to this vehicle
- chainedPosition
  - type : int
  - Position inside the convoy of chained vehicles
- toBeChainedVehicles
  - type : Vec(URI)
  - x-ngsi: OrderedMap { "type": "Relationship" }
  - List of vehicles to be chained to the vehicle
- suppliedPower
  - type : float
  - Current power being provided by the vehicle to others
- suppliedEnergy
  - type : float
  - Ongoing counter representing the energy provided by the vehicle to others
- features
  - Vec(Skill)
  - List of special features that the vehicle supplies
- sensors
  - Vec(TemperatureSensor)
  - List of temperature sensors with the current value. To be replaced by devices linked by a relationship list.
- batteryCurrent
  - type : float
  - Flow of current from battery to inverter. Positive value for discharging, negative for charging the battery.
- inverterCurrent
  - type : float
  - Flow of current from inverter to machine
- batteryVoltage
  - type : float
  - Voltage of the battery
- batteryPower
  - type : float
  - Power flow from battery to inverter. Positive value for discharging, negative for charging the battery.
- stateADStack
  - State as reported by the vehicles autonomous driving system
  - Idle, OnRoute, StopReached, Error
- stateCoupling
  - enum : Free, Chaining, Chained
  - State of the coupling/chaining

### HydrogenTank
- id 
  - Unique identifier of the tank
  - example: urn:ngsi-ld:HydrogenTank:11ea1c5c-5aa6-11e3-8244-4b32063ca31c
- type : 
  - enum : HydrogenTank
  - NGSI Entity type. It has to be HydrogenTank
- temperature
  - type : float
  - x-ngsi	{"unitCode":"K"}
  - Temperature of the tank
- pressure
  - type : float
  - x-ngsi	{"unitCode":"MPa"}
  - Pressure of the tank

### TemperatureSensor
- name
  - type : string
  - Name of the sensor
- temperature
  - type : float
  - Temperature value

### CarpoolInformation
- passengersOnBoard
  - type : bool
  - Additional car pool users in vehicle
- passengerBoarding
  - type : bool
  - Pickup of additional car pool users expected

### Notification
- id
  - Unique identifier of the entity
- type
  - enum : [ Notification ] 
- subscriptionId
  - type : string
  - Unique identifier of the subscription
- notifiedAt
  - type : string (date-time as above)
  - Time of Notification
- data
  - type : NotificationPayload

### NotificationPayload
- id
  - type : string
  - unique identifier of the entity
- type 
  - enum : [ Payload ]

### Place
- oneOf : GeoJSON Point, LineString, Polygon, MultiPoint, MultiLinePoint, MultiLineString, MultiPolygon; each with:
**required**:
- coordinates
- type
**optional**
- bbox

## Ontology Design

- [x] Trip:
  - subclass of *io-core:journey*
- [ ] TripRequest
- [ ] CustomerPreferences
- [x] User
  - subclass of *io-core: movable Agent*
- [ ] TripProposal
- [x] Skill
  - subclass of *bfo:quality*
- [x] Cab
- [x] Pro
- [x] Vehicle
  - subclass of *io-core:vehicle*
  - created as "NeMo_vehicle"
  - preflabel: vehicle, rdfs:label: nemo vehicle 
- [x] HydrogenTank
  - subclass of *bfo:object*
- [x] TemperatureSensor
  - subClass of *bfo:object*
- [x] CarpoolInformation
  - subClass of *bfo: generically dependent continuant*
- [ ]  Notification
- [x]  NotificationPayload
  - subClass of *bfo: generically dependent continuant*
- [x] Place
  - alignment between GeoJSON Vocab and IO-core