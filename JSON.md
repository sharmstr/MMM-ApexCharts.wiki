## Fetching chart data via JSON endpoint ##

In order to get data via JSON api, you need to add the **chartJsonUrl** option when calling the module.

 ```javascript

chartJsonUrl: 'http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired'


 ```

By default, the chart data will only load at runtime.  If you want to schedule the data to update the chart at a specific interval, you need to add the **chartInterval** option.  The interval is in milliseconds .  So, to update every 60 seconds you would use:

```javascript

chartInterval: 1000 * 60


 ```

Depending on the the type of chart, you may also have to add the **chartJsonSeriesFormat** option.

### Option values: ###

Value  | When to Use | Sample Data
------------- | ------------- | -------------
paired  | This is the default value.  Its used for simple bar and line charts. | [JSON Paired](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired)
pie| Used for pie, radial and donut charts. | [JSON Pie](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired2)
stacked|  Used for stacked bar and column charts. | [JSON Stacked](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/stacked)

```javascript

chartJsonSeriesFormat: 'pie'


 ```

## Examples ##

