Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:
* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)

### Data types used

The required input formats are given in [data type; units]. The required file and field names are give in *italics* either with, or without file extension. For example the wind data file is named *wind.csv*, has a field named *speed* [Float; km/h], where values of wind speed are given as floating point numbers and in units of km/h.

File and field names are hard-coded.

+ **Wind conditions** 

    The data is given for certain time range and includes wind forecast for the coming hours.

    The CSV file *wind.csv* includes the following fields:

    + *speed* [Float; km/h] 

        The wind speed

    + *direction* [Integer; degrees] 

        The wind direction 

    + *starttime* [String; YYYY-MM-DD hh:mm:ss]

        Timestamp of *speed* and *direction*

+ **Event reports.**

    The ESRI shapefile *reports*, type:Point, includes the following fields:

    + *id* [Integer]

        Unique ID of an event.

    + *civilDmg* [Integer]

        Gives the number of humans at the event location who are injured by the event.

    + *dmgType* [String; building/fire/tree]

        Gives which type of damage is cause by the event. It can be *building* = collapsed building, *fire* = burning fire or *tree* = fallen tree.

    + *starttime* [String; YYYY-MM-DD hh:mm:ss]

        Timestamp of the report that first reported the event as active.

    + *endtime* [String; YYYY-MM-DD hh:mm:ss]

        Timestamp of the report that first reported the event as resolved.

    + *unitOnSite* [String; firestation:NAME hospital:NAME]

        Gives if any units were dispatched to the event. The names of the firestation and/or hospital where the units are sent from are given as firestation:NAME or hospital:NAME.

    + *resolved* [String; yes/no]

        Gives if the event is active or already resolved.

+ **Road network**

    Road network data downloaded from OpenStreetMap.

    ESRI shapefile named *Roads*, type:Point.

+ **Hospitals**

    ESRI shapefile named *hospital*, type:Point, includes the following fields:

    + *id* [Integer]

        ID of the feature.

    + *name* [String;]

        Name of the hospital.  

    + *address* [String;]

        Address of the hospital.   

+ **Fire stations**

    ESRI shapefile named *firestation*, type:Point, includes the following fields:

    + *id* [Integer]

        ID of the feature.

    + *name* [String;]

        Name of the firestation.  

    + *address* [String;]

        Address of the firestation.
        
### Data model
This is our general data model for reading reports. A report is recorded by the Command & Control centre of field crew and they are updated dynamically. Depending on the type of the roadblock, different units have to be mobilised, because not all obstacles can be removed by the fire fighters.

![Data model](https://github.com/balazsdukai/GEO1005-StormManager/blob/master/document/data_model.png)
