Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:
* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)

## Data model
This is our general data model for reading reports. A report is recorded by the Command & Control center of field crew and they are updated dynamically.

![Data model](https://github.com/balazsdukai/GEO1005-StormManager/blob/master/document/data_model.png)

### Scenario—Blocked road
In this case there is an obstacle on the road which has to be removed. Depending on the type of the obstacle, different units have to be mobilised.