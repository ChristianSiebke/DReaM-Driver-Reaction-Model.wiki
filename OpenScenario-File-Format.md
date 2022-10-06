OpenScenario `.xosc` files are used to define the dynamic aspects of the simulation and in this case mainly utilized by the OpenPass framework functionalities to define agents and the rules they obliege.  
The [ASAM OpenSCENARIO: User Guide](https://releases.asam.net/OpenSCENARIO/1.0.0/ASAM_OpenSCENARIO_BS-1-2_User-Guide_V1-0-0.html) gives a good overview over the file format and all it's possibilities. 
While OpenPASS and DReaM make use of a wide range of what OpenSCENARIO offers, it should be said that they only depict a subset of these possibilities and many features the format offers cannot be supported.

### Particularities with DReaM

As the DReaM navigation module differs from the core framework's, some particularities concerning the defnition of navigation decisions the agents are supposed to make have to be brought into account. This problem arises as OpenPASS is currently lacking an interface to access needed information from the `Scenario.xml`, so it has to be parsed redundantly. In particular, the representation of lanes and the possibility to set waypoints to specific lanes poses a contrast to OpenPASS. For DReaM to be able to correctly handle the wanted wayfinding-behaviour, the waypoint(s) an agent should follow should be given in the following format:


### Route xml structure 

The `Route` an agent will take is defined by one or multiple `Waypoint`s. OpenSCENARIO defines multiple ways to define the position of these `Waypoint`s (see [openSCENARIO](https://www.asam.net/static_downloads/ASAM_OpenSCENARIO_V1.2.0_Model_Documentation/modelDocumentation/)).  DReaM supports the definition of LanePosition and RoadPosition. Unfortunatley, openPASS only supports RoadPosition. 

#### Example

```
<RoutingAction> 
  <AssignRouteAction> 
    <Route>
	<Waypoint> 
	  <Position> 
	     <RoadPosition roadId="1" t="-1.0" s="0"/> 
	  </Position> 
	</Waypoint> 
	<Waypoint> 
	  <Position> 
	     <RoadPosition roadId="17" t="-1.0" s="0"/> 
	  </Position> 
	</Waypoint> 
	<Waypoint> 
	  <Position> 
	    <RoadPosition roadId="4" t="1.0" s="0.0"/> 
	  </Position> 
	</Waypoint>
    </Route>
  </AssignRouteAction>
</RoutingAction>
```
