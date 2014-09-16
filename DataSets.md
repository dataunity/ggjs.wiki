A DataSet describes how to find and load data.

Properties
----------
* name - [String] unique name for the DataSet (within the DataSets collection). Required.
* values - [Array of Objects] if specifying the data manually, place it here. The format is described below. Required if `url` isn't specified, otherwise optional.
* url - [String] the url where the data can be found. Required if `values` isn't specified.
* contentType - [String] describes how the data at a url is stored. Common values are "text/csv" and "text/tab-separated-values". Use [IANA media types](http://www.iana.org/assignments/media-types/media-types.xhtml). Optional.
* dataTypes - [Object] mapping of field names to data types. Field names are used as keys in the Javascript Object and the Javascript name of the datatype is used as the value. If the data is already in the right format then dataTypes doesn't need to be used, but useful for cases where numbers have been stored in strings. Optional. E.g:
<pre>
var dataset = {
    name: "example", 
    dataTypes: {"y": "number", "isAThing": "boolean"},
    values: [
        {"x": 1, "y": "100", "isAThing": "true"}, 
        {"x": 2, "y": "200", "isAThing": "false"}
    ]
};
</pre>

Data Format
-----------
Internally GGJS works with data in a particular format - arrays of Javascript objects (in other words the format that's usually used for D3). Data will be automatically loaded in this format if the url is specified (with a supported content type):
<pre>
var data = [
  {"name": "Bob", "age": 40},
  {"name": "Alice", "age": 30},
]
</pre>
When data is loaded, the values property holds data in this format.