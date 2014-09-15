Controls what is drawn on a plot. The `geom` property determines the type of output used to show data points, e.g. points (for a scatterplot) or bars (for a bar chart).

Properties
----------
* data - [String] name of dataset to use as data source. Optional if default data for the plot is set, otherwise required.
* geom - [String] the type of geometry to use to represent data. One of "point", "bar" or "text". Required.
* aesmappings - [Array of AesMapping] collection of mappings of data fields to aesthetic output. See AesMapping. Required.
* position - [String] position adjustment, one of "stack" or "dodge". Optional.
