** Describe the objective of the SDSS with reference to the chosen scenario.
List, describe and illustrate its main features, covering the different components of a SDSS:
* User Interaction
* Data
* Analysis
* Visualization
* Reporting

---

**Scenario: Crisis Management in a Storm event** 

## User Requirements

+ the system should have quick response, be fast
+ simple interface with simple and straightforward operations
+ simple visualizations that can be understood at a glance
+ speed of response is prior to accuracy
+ direction of the storm and how long is it going to last
+ output as a layer and then use QGIS print composer to print or send digitally
+ user selects the data, and he should be aware of which data to select

## Decisions

---------------------------------------

+ How many events are happening? And what is the information of these events including status,civil damage, type etc.
+ Whether an event has been resolved
+ Which event need to be provided help first?
      + event with civil damage
      + event with more people involved
      + fire event should be given more attention in case the event will expand
+ Which facilities should take charge of a certain event
+ What is the shortest route from an event to the facilities assigned
 
----------------------------------------

+ Which are the blocked roads?
+ What is the affected area that has to be considered? 
+ Which areas need to be provided help first?
	+ dangerous industries
	+ schools
	+ hospitals
+ How many fire trucks are needed?
+ How to keep in contact with the citizens?
+ Areas with dangerous industries

## What will it do?

**General input and output:**

--------------------------------------------

+ Input:
      + Layers already loaded into QGIS. The input layers include report layer, hospital layer, fire station layer, road network layer.
      + Storm information
+ Output:
      + QGIS report layer with facilities assigned
      + Route layer containing shortest routes from event to facilities

+ The analysis functions are preset. Basically the user is able to perform impact assessment with less "clicks" than normal, because the plugin takes care of the details. This way time is saved.

--------------------------------------------
+ Input:
	+ Layers already loaded into QGIS. The input layers are both hazard and impact layers.
	+ mouse input as click on a point or trace a polygon
+ Output:
	+ QGIS layers, these can be printed on demand
	+ Modify the blocked roads (e.g. add or remove road blocks) based on click-input from the user.
	+ Add risk area based on polygon input from the user.
+ The analysis functions are preset. Basically the user is able to perform impact assessment with less "clicks" than normal, because the plugin takes care of the details. This way time is saved.

**Specific inputs and outputs:**

----------------------------------------------

+ Event display:
      + Input:
           + report layer
           + symbol files (.svg file) 
      + Output:
           + event features which are symbolized

+ Facilities assigned:
      + Input:
           + report layer
           + fire station layer
           + hospital layer
           + road network layer
      + Output:
           + modified report layer with assigned facilities information 

+ Shortest route:
      + Input:
           + report layer
           + fire station layer
           + hospital layer
           + road network layer
      + Output:
           + route layer with all the routes calculated

----------------------------------------------
+ Blocked roads:
	+ Input: 
                + reported accidents/road blocks (trees, collapsed buildings, damaged road surface etc.)
		+ road network
		+ topography
	+ Output:
		+ An updated road network with the integrated road blocks. The new dead ends should be accounted for in any route calculation.
		+ Send the updated road network to the crisis management fleet (firefighters, ambulance etc.).

+ Affected area and where to help first:
	+ Input:
		+ hazard layer(s) (reported property damage and reported civil damage)
		+ buildings layer, including the type of buildings
		+ topography 
	+ Output:
		+ A thematic layer showing the affected areas and the level of the damage.
		+ If special locations fall inside the affected area, they are highlighted on the map. Special locations include: dangerous industries, hospitals, schools, power plants, petrol stations.
		+ Level of highlighting in affected areas:
			1. (Highest) civil damage
			2. Special locations in highly damaged areas
			3. Special locations in damaged areas

+ How many fire trucks are needed:
	+ Input:
		+ fire hazard layer (reported fires)
		+ buildings (with type)
	+ Output:
		+ Numbers showing the required nr. of fire trucks above the affected areas.
		+ Highlight special locations if they are on fire.


## 27.11.2015 – 1st project discussion with supervisor	

User group: 

+ The C&C Center decision makers who are working probably in a group, staring at a big (touch)screen and checking the events popping up. They will make their decisions based on what happens where, how urgent and how severe the event is. 
+ The SDSS have a simple user interface where they can select different base maps (satellite image or road network), events are depicted with simbols, users can place simbols (drag & drop), delineate damaged areas based on damage type and level

## Information flow in the SDSS
![](https://github.com/balazsdukai/GEO1005-StormManager/blob/master/document/data_model_draft/information_flow.png)