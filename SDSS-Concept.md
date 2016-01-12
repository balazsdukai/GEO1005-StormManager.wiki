### Scenario: Crisis Management in a Storm event 

## Decisions

+ How many events are happening? And what is the information of these events including status,civil damage, type etc.
+ Whether an event has been resolved
+ Which event need to be provided help first?
      + event with civil damage
      + event with more people involved
      + fire event should be given more attention in case the event will expand
+ Which facilities should take charge of a certain event
+ What is the shortest route from an event to the facilities assigned

## What will it do?

**General input and output:**

+ Input:
      + Layers already loaded into QGIS. The input layers include report layer, hospital layer, fire station layer, road network layer.
      + Storm information
+ Output:
      + QGIS report layer with facilities assigned
      + Route layer containing shortest routes from event to facilities

+ The analysis functions are preset. Basically the user is able to perform impact assessment with less "clicks" than normal, because the plugin takes care of the details. This way time is saved.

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

## 27.11.2015 – 1st project discussion with supervisor	

User group: 

+ The C&C Center decision makers who are working probably in a group, staring at a big (touch)screen and checking the events popping up. They will make their decisions based on what happens where, how urgent and how severe the event is. 
+ The SDSS have a simple user interface where they can select different base maps (satellite image or road network), events are depicted with simbols, users can place simbols (drag & drop), delineate damaged areas based on damage type and level

## Information flow in the SDSS
![](https://github.com/balazsdukai/GEO1005-StormManager/blob/master/document/data_model_draft/information_flow.png)