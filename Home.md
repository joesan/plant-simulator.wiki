Welcome to the plant-simulator wiki!

#### To Dispatch a OnOffType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/1/dispatch`

Payload:
  ```javascript
  {
    "powerPlantId" : 1,
    "command" : "turnOn",
    "value" : true,
    "powerPlantType" : "OnOffType"
  }
```
#### To ReturnToNormal a OnOffType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/1/dispatch`

Payload:
  ```javascript
  {
    "powerPlantId" : 1,
    "command" : "turnOn",
    "value" : false,
    "powerPlantType" : "OnOffType"
  }
```
[OR]

#### To ReturnToNormal a OnOffType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/1/release`

Payload:
  ```javascript
  {
    "powerPlantId" : 1
  }
```
You might wonder why I need a Payload, but hang tight - I would like to have the option to ReturnToNormal at a specific power value! Hence the need for this Payload at the moment!

#### To Dispatch a RampUpType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/2/dispatch`

Payload:
  ```javascript
  {
   "powerPlantId" : 2,
   "command" : "dispatch",
   "value" : 800.0,
   "powerPlantType" : "RampUpType"
  }
```

#### To ReturnToNormal a RampUpType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/1/release`

Payload:
  ```javascript
  {
    "powerPlantId" : 1
  }
```
You might wonder why I need a Payload, but hang tight - I would like to have the option to ReturnToNormal at a specific power value! Hence the need for this Payload at the moment!

#### To fetch the PowerPlant details
URL: `http://localhost:9000/powerPlant/2/details`

#### To fetch the PowerPlant telemetry
URL: `http://localhost:9000/powerPlant/2/telemetry`