An attempt to implement Layered Graphics in JavaScript. This uses the Grammar of Graphics to map data to visual elements. D3 is used as the graphics rendering library.

Examples of GGJS visualisations can be seen [here](http://dataunity.github.io/ggjs/examples/index.html).

The project is inspired by Hadley Wickham's work on Layered Graphics, particularly GGPlot2 in R.

Documentation
-------------

* [Plot](https://github.com/dataunity/ggjs/wiki/Plot) - A visualisation
* Renderer - Draws a plot
* [DataSet](https://github.com/dataunity/ggjs/wiki/DataSets) - Data for a visualisation
* [Layers](https://github.com/dataunity/ggjs/wiki/Layers) - Defines how data is drawn on the plot
* Scales - Transforms data from data space into plot space
* Axes - Position guides on the plot so data values can be read

Example
-------
A plot can be drawn to the page by creating a spec then rendering it. More examples can be found in the "examples" directory of the project.
<pre>
// Create a plot spec to describe the visualisation
var spec = {
    "selector": "#chart",  // Where to draw the chart (CSS Selector)
    "coord": "cartesian",  // Draw an x/y axis chart
    "width": 500,
    "height": 400,
    "padding": {"left":30, "top":10, "bottom":30, "right":10},
    "data": [
        {
            "name": "data",
            "url": "data/product_stock.csv",  // Where to find the data
            "contentType": "text/csv"
        }
    ],
    "scales": [
        {"name": "x", "type": "ordinal"},  // How to map data to visuals
        {"name": "y", "type": "linear"},
        {"name": "color", "type": "category10"}, // Use D3 colours
    ],
    "axes": [
        {"type": "x", "scale": "x"},
        {"type": "y", "scale": "y"}
    ],
    "layers": [
        {
            "data": "data", // Use the dataset called "data"
            "geom": "bar",  // Use bar geometry (to make a bar chart)
            "aesmappings": [
                {aes: "x", field: "Product"},  // Map the data fields
                                               // to visual elements
                {aes: "y", field: "Stock"},
                {aes: "fill", field: "Product", scale: "color"}
            ]
        }
    ]
};

// Turn the JSON spec into a plot definition and draw it
var plot = ggjs.plot(spec);
var renderer = ggjs.renderer(plot);
renderer.render();
</pre>

Testing
-------
The tests are written using Jasmine. Tests can be run with the following command from the project root directory (assuming the NPM modules have been installed and you have grunt-cli installed):
<pre>
grunt
</pre>