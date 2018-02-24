Welcome to the plant-simulator wiki!

## What is Plant Simulator?

By this we mean a PowerPlant whose operation can be simulated. We sort of are constructing a digital twin that follows what the PowerPlant does.

Normally in a PowerPlant, there are several power producing units. Each one of these power producing units could be turned on which means or in other words, it can be ramped up. The other way around should also be possible which means I can be a power consuming unit in a PowerPlant and this power consuming unit could be seen as a load to which I can send a singal so that I consume power from the grid.

This simulation does exactly that. I can register either a power producing unit or a power consuming unit with this simulation application. When registering these units, I specify how much power each one has and how much power I can ramp up or ramp down. I then expose an API with which I can communicate with the simulator.

## What potential problem could the plant-simulator solve?

In the world of de-centralized energy systems, one can think of several ways or orchestrating the operations of a de-centralized power plant. In this regard, the plant simulator does exactly that. It can orchestrate the operation of a de-centralized power plant. Based on demand, we can send signals to the power plant so that the plant could be steered. But we also need to know the status of our steering in near real time so that we can take corrective actions. For example., by closely following the steering of a power plant, we could know if the plant is doing what it is supposed to do.

## What is the technology stack behind plant-simulator?

The API's are built using:

1. Play Framework
2. Slick
3. Monix
4. Akka
5. MySQL

Additionally, a Kafka broker is employed with which we can send signal status which can then be visualised! [Currently this is under development]
