The **D**river **Rea**ction **M**odel is built from several components that work together to best simulate the behaviour and specific reactions of a human driver inside the simulation framework. The following should give a good overview about the different parts of the module as well as how they interact.

# Structure DReaM
![DReaM_Structure](https://user-images.githubusercontent.com/66665605/194073482-98cf8099-fe9a-4d9c-a4d4-1a506bccca5e.png)

## DReaM Modules

### Perception Sensor
This component perceives all the information from the surrounding agents as well as the information from the ego agent. Algorithm based on ray tracing (hidden agents are not perceived). In addtion, the infrastructure (road network and traffic signs) is perceived (implementation of own infrastructure representation).  

### CognitiveMap
The cognitive map represents the current situation. All information is stored and interpreted here. In addition, the reaction time is also modeled here. 

#### Interpreters
Here, the perceived information is interpreted according to different categories. Based on the interpretation status, the current situation is analyzed and a situation awareness is built up.

##### CollisionInterpreter
Analyze the current collision status. Is a collision imminent?

##### ConflictSituationInterpreter
Does the ego agent have a conflict situation with a observed agent? Does their trajectories will intersect?

##### CrossingInfoInterpreter
Here the current junction phase of the ego agent is determined. 

##### FollowingInterpreter
Does the ego agent follow a leading agent?

##### RightOfWayInterpreter
This interpreter determines the right of way situation

##### TargetLaneInterpreter
Determines the next lane to reach the target.

##### TargetVelocityCalculation
Determines the target velocity of the current phase.

### Gaze Movement

### Action Decision

### Navigation
Agents use their navigation module to determine their path in the simulated environment. Therefore it uses information from the `WorldRepresentation` as well as the `Route` and `Waypoints` imported from the `scenario.xosc` file. With every timestep, it is checked wether or not the current navigation goal is already set. If not, the shortest path to the next waypoint is calculated and an updated navigation decision is provided.



### TrafficSignMemory

## A simplified walk-through through the simulation

### Simulation start up
* import configuration files and convert the information
* build a representation of the 'world' described by them
* spawn agents according to the scenario's given rules

### What happens every timestep?
For reasons of clarity, a rough overview throughout a single agent's actions are considered.
* sensor converts and integrates information into an internal road network structure
* sensor provides information visible/tetectable for the agent
* information is forwarded to the main components of DReaM 
* environment informations are interpreted and processed
* calculated and applied to the agent are:
TODO: korrekte namen!  
   * target acceleration 
   * lateraler versatz
   * differenzwinkel
   * turning indicator state
   * break status

### Simulation finish 
* Information stored in the `AgentStateRecorder` is written to `DReaMOutput.xml`