## Fetching chart data via JSON endpoint ##

In order to get data via JSON api, you need to add the chartJsonUrl option when calling the module.

`
chartJsonUrl: 'http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired'
`

Depending on the the type of chart, you may also have to add the chartJsonSeriesFormat option.

Option values:

First Header  | Second Header
------------- | -------------
Content Cell  | Content Cell
Content Cell  |  \| 

paired:  This is the default value.  Its used for simple bar and line charts.  Sample data: [JSON Paired](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired2)

pie:  Used for pie, radial and donut charts.  Sample data: [JSON Pie](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/pie)

stacked:  Used for stacked bar and column charts.  Sample data: [JSON Stacked](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/stacked)