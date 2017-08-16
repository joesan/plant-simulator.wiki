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

#### To Dispatch a RampUpType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/2/dispatch`

Payload:
  ```javascript
  {
   "powerPlantId" : 2,
   "command" : "dispatch",
   "value" : 100.0,
   "powerPlantType" : "RampUpType"
  }
```

#### To ReturnToNormal a RampUpType PowerPlant:
URL:
  `http://localhost:9000/powerPlant/2/dispatch`

Payload:
  ```javascript
  {
   "powerPlantId" : 2,
   "command" : "returnToNormal",
   "value" : 100.0,
   "powerPlantType" : "RampUpType"
  }
```

#### To fetch the PowerPlant details
URL: `http://localhost:9000/powerPlant/2/details`

#### To fetch the PowerPlant telemetry
URL: `http://localhost:9000/powerPlant/2/telemetry`