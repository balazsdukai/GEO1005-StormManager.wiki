Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:
* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)


## **Spatial Analysis**
### introduction

The data needed for spatial analysis are four layers in this case, they are: report layer, road network layer, facility layers including hospital layer and fire station layer. Our plugin focuses on the management of crisis, so it should provide a quick access to make a reasonable decision. In this condition, our plugin provides a spatial analysis of shortest route to help the decision makers to make a first choice which is helpful to a crisis event as soon as possible.
### Analysis workflow
First, the plugin reads all the data it needs according to the names of the layers. It saves report layer as event layer, if users choose one of the event in this layer, it will be saved as origin and all the fire stations and sometimes hospitals as well will be saved as destinations. The plugin calculates the shortest routes from this event to all the fire stations and hospitals, then choose the "shortest shortest route" as the result. Whether a hospital will be involved depends on if there is anyone hurt in this event.


