A Plot represents a single visualisation.

Creating a Plot
---------------
The easiest way to create a plot is to define a plot spec in JSON and pass it to the plot creator function:
<pre>
var spec = {
   "coord": "cartesian",
   ...
};
var plot = ggjs.plot(spec);
</pre>

The plot can then be drawn to the page using a Renderer.

<pre>
var renderer = ggjs.renderer(plot);
renderer.render(); # Plot is drawn on the screen
</pre>

Properties
----------
* selector - [String] the CSS style selector to contain the plot [Should selector be in render() rather than Plot def???]
* width - [Integer] width of the plot in pixels
* height - [Integer] height of the plot in pixels
* padding - [Object] padding from the outside border of the plot to the plot area. Object containing "left", "right", "top" and "bottom" with integer values in pixels
* coord - [String] the coordinate system used for the Plot. One of "cartesian" (x/y plots, like bar charts) or "polar" (e.g. pie charts)
* data - [Array of DataSet]. See DataSets
* axes - [Array of Axis]. See Axes
* scales - [Array of Scale]. See Scales
* layers - [Array of Layer]. See Layers