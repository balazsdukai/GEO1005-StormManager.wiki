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
First, the plugin reads all the data it needs according to the names of the layers. It saves report layer as event layer, if users choose one of the event in this layer, it will be saved as origin and all the fire stations and sometimes hospitals as well will be saved as destinations. The plugin calculates the shortest routes from this event to all the fire stations and hospitals, then choose the "shortest shortest route" as the result. Whether a hospital will be involved depends on if there is anyone hurt in this event. All the routes will be saved to a new layer called route but in our case, the route itself is not the most important, it is important to know which facility should be assigned to this event. After calculating the shortest route, both the origin(event) and the destinations(facility) will be recorded, if the users press assign button, then the facilities will be assigned to this event. For decision makers, it is clear to see which facilities should take charge of which event, and further work like contacting corresponding facilities to deal with the event will be easier, and also if the decision maker wants to review the whole crisis, it will be clear to know which facility is responsible for a certain event.

Besides, sometimes only assigning the closest facilities is not enough or not always suitable. For example, if the closest facilities are not capable of dealing with this event or not enough staff are there, ready for crisis responses, then other facilities should be assigned to solve the event. So our plugin also provides the possibility that the user can choose any facility they want to assign to the event, this functionality extends the usability of the plugin, making it more fit in reality.

### Spatial analysis algorithm used

The shortest route analysis uses Dijkstra algorithm, and our plugin calculate the routes from one event to all the facilities, and compare them to choose the shortest one. If there is no civil damage in a event, then it will only calculate one route to the closest fire station, otherwise it will figure out two routes including one route to closest hospital.

### functions created for data analysis

There are four functions created for data analysis.

 def getNetwork(self):
        roads_layer = uf.getLegendLayerByName(self.iface, 'Roads')
        if roads_layer:
            # see if there is an obstacles layer to subtract roads from the network
            obstacles_layer = uf.getLegendLayerByName(self.iface, "Obstacles")
            if obstacles_layer:
                # retrieve roads outside obstacles (inside = False)
                features = uf.getFeaturesByIntersection(roads_layer, obstacles_layer, False)
                # add these roads to a new temporary layer
                road_network = uf.createTempLayer('Temp_Network', 'LINESTRING', roads_layer.crs().postgisSrid(), [], [])
                road_network.dataProvider().addFeatures(features)
            else:
                road_network = roads_layer
            return road_network
        else:
            return