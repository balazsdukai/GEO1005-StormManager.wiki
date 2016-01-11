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

                Timestamp of speed and direction

+ **Event reports.**

The ESRI shapefile *reports* includes the following fields:

+ *id* [Integer]

            Unique ID of an event.

+ *civilDmg* [Integer]

            Gives the number of humans at the event location who are injured by the event.

+ *dmgType* [String; building/fire/tree]

            Gives which type of damage is cause by the event. It can be *building* = collapsed building, *fire* = burning fire or tree = fallen tree.

        
## Data model
This is our general data model for reading reports. A report is recorded by the Command & Control centre of field crew and they are updated dynamically. Depending on the type of the roadblock, different units have to be mobilised, because not all obstacles can be removed by the fire fighters.

![Data model](https://github.com/balazsdukai/GEO1005-StormManager/blob/master/document/data_model.png)
