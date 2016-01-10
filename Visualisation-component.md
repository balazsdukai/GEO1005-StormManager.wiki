Describe the rationale behind the choice of visualisation techniques for the given scenario.

Describe in specific terms the visualisation component of the SDSS:
* visualisation elements (maps and/or charts)
* design characteristics of individual elements
* functions created for data visualisation
* other packages and functions used for data visualisation (if any)

### Rule-based event symbols

Events are differentiated in their type of damage (fire, fallen tree, collapsed building), in their state (active, resolved) and whether humans are injured in the event or not. Respectively this differentiation is reflected in the symbols as well. The state of an event displayed with alternating colours, where red indicates active or unresolved events, and and black indicates resolved events. The type of the damage is indicated with the shape of the symbol, thus each damage type has a unique symbol shape. The symbol shape should resemble the damage it depicts. At last, if there are humans injured by the event a human figure appears besides the event's symbol.

### Charts of the current wind conditions

These charts give a quick overview of the current and future wind conditions in the area. For disambiguation the date of the wind data is displayed in the top left corner.

**Wind rose chart**

This chart shows the frequency and speed of wind blowing from each direction. The longer a bar in the radial diagram is, the wind coming from that direction is more frequent. Each spoke is divided by colour into wind speed ranges. The radial length of each spoke around the circle is the percentage of time that the wind blows from that direction. The wind speed is given in km/h, while the wind directions are displayed with the compass directions.

**Wind speed over time chart**

The bar chart shows what wind speeds can be expected in the coming hours in the area. The horizontal red line marks the point of highly dangerous wind speed (hurricane) which poses a safety hazard on every unit working on the field. On the x-axis of the chart the hours are marked, on the y-axis the wind speeds in kmh are marked.

    def plotChart() comes here when its finalized

