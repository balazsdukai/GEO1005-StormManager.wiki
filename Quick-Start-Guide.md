Provide simple step by step instructions on how to use the plugin.
Start with details for loading the scenario, and setting it running.
Give an example of one task that demonstrates the plug-in use.

## Quick guide of the plugin
### Load data

Open QGIS and open the .qgs project called stormManager which includes all the data we need for this crisis management. After loading the data, you may find the symbols are question mark, that's because it is one of the functionality of our plugin to display symbols according to the type of the event.

### Load plugin

Install our plugin named "Storm Manager" and you may find when you load the plugin, the symbols will change.

### Display functionality

Currently, the symbols are categorized in 3 ways. The first one is by the status of the event, the red symbol means the event is still active not solved, the black one means the event is settled. Secondly, by the type of event, our plugin currently supports fallen tree, collapse buildings and fire. Thirdly, by whether there is civil damage in this event, if there is, then the symbol will consist of two parts, with one person in this symbol and if not, only the symbol for the event itself.

Moreover the Wind Info tab provides an overview of the current and forecast wind conditions. See more on this under the *Visualisation component* section of this Wiki.

### Shortest route

Use the select features functionality in QGIS to choose one event which you want to calculate the shortest route, then click shortest route button, you will get the shortest route to the closest fire station or fire station and hospital depending on whether there is civil damage in this event.

Click clear routes to clear all the routes.

### Assign & Clear assignment

There are two ways to assign facilities to the event:

* calculate the shortest route then click assign button, you will assign the facilities calculated by shortest route to this event.

* If you are not satisfied with the result from shortest route or you want to assign them by yourself, you can use the select functionality in QGIS to choose several facilities and click assign. The plugin will assign them at the same time.


If you want to clear the assignment, just choose the event then click clear assignment button.

*Note: the assignment functionality will check whether a facility has already been assigned to this event so that the assignment won't be doubled. After assignment, you can find it in report layer, in unitOnSite field.

