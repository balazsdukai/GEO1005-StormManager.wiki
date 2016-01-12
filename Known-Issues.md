**1. Plugin doesn't load**

When loading the plugin, the QGIS project file "stormManager.qgs" has to be loaded first and open the plugin only after. Otherwise the plugin doesn't find tha data it is looking for, doesn't load and gives two errors:

*AttributeError: 'SpatialDecisionDockWidget' object has no attribute 'eventlayer'*

*IndexError: list index out of range*

If you keep getting errors even after closing the plugin, loading the project and reopening the plugin, restarting QGIS solves the issue.

**2. Wind chart disappears**

If the layer selection is changed in the Event Info tab, the data from the wind charts disappear. Wind data can only be analysed prior changing the layer selection in the Event Info tab.
