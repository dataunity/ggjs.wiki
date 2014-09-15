Controls what is drawn on a plot. The `geom` property determines the type of output used to show data points, e.g. points (for a scatterplot) or bars (for a bar chart).

Properties
----------
* data - [String] name of dataset to use as data source. Optional if default data for the plot is set, otherwise required.
* geom - [String] the type of geometry to use to represent data. One of "point", "bar" or "text". Required.
* aesmappings - [Array of AesMapping] collection of mappings of data fields to aesthetic output. See below. Required.
* position - [String] position adjustment, one of "stack" or "dodge". Optional.

AesMappings
-----------
Aesthetic mappings determine which data fields are mapped to aesthetics on the plot. For example, in a bar chart you can map a field to the "y" aesthetic to determine the height of the bars. You could also map another variable to the colour of the bars. 

Aesthetic mappings use a "scale" to adjust data values so they display appropriately in a plot. If you had a data field with measurements of peoples heights in metres (say 0 to 2 metres) and you wanted to display them as bars on a chart, then you would use a "scale" to convert these measurements to plot space (e.g. between 0 and 450 pixels). For more about scales, see the Scales section.

AesMapping Properties
---------------------

* aes - [String] the aesthetic to display on the plot. This will vary for different plot types, but typically one of "x" (for the x axis), "y" (for the y axis) or "color". See plot examples for more options. Required.
* field - [String] the name of the data field to use. Must match a field name in the current dataset (set in either the Layer or the default DataSet for the plot). Required.
* scale - [String] the name of the scale to use. Required.