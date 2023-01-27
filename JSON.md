## Fetching chart data via JSON endpoint ##

In order to get data via JSON api, you need to add the **chartJsonUrl** option when calling the module.

 ```javascript

chartJsonUrl: 'http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired'


 ```

By default, the chart data will only load at runtime.  If you want to schedule the data to update the chart at a specific interval, you need to add the **chartJsonInterval** option.  The interval is in milliseconds .  So, to update every 60 seconds you would use:

```javascript

chartJsonInterval: 1000 * 60


 ```

Depending on the the type of chart, you may also have to add the **chartJsonFormat** option.

### Option values: ###

Value  | When to Use | Sample Data
------------- | ------------- | -------------
paired  | This is the default value.  Data is in a two dimensional array where the 1st index is the x axes value and the 2nd index is the y axes value. The x value can be numeric or a category. | [JSON Paired](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired)
labels or categories| Chart requires either "labels" defined in chart options or "categories" in x-axis options. | [JSON w/ lables](http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/stacked)


## Examples ##
Fetching chart data from JSON API
````javascript
{
      module: "MMM-ApexCharts",
      position: "top_center",
      header: "Sample Chart JSON",
      config: {
        chartID: 2,  // Important when more than one chart
        chartDataLabels: false,
        chartJsonFormat: 'paired',
        chartJsonInterval: 1000 * 60, // fetch JSON data every x milliseconds
        chartJsonUrl: 'http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/paired',
        chartMonochromeColor: '#ffffff',
        chartConfig: {
          chart: {
            type: 'bar',
            zoom: {
              enabled: false,
            }
          },
          series: [],
          noData: {
            text: 'Loading...'
          },
          xaxis: {
            type: 'category',
            tickPlacement: 'on',
            labels: {
              rotate: -45,
              rotateAlways: true
            }
          }
        }
      }
    }
````
[[https://github.com/sharmstr/MMM-ApexCharts/blob/master/.github/sampleJson.png|alt=sampleJson]]

Fetching chart data from JSON API to create stacked chart
````javascript
{
      module: "MMM-ApexCharts",
      position: "top_center",
      header: "Sample Stacked Chart JSON",
      config: {
        chartID: 4,  // Important when more than one chart
        chartDataLabels: false,
        chartJsonFormat: 'labels',
        chartJsonInterval: 1000 * 60, // fetch JSON data every x seconds
        chartJsonSeriesName: 'series',
        chartJsonUrl: 'http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/stacked',
        chartConfig: {
          chart: {
            type: 'bar',
            stacked: true,
            zoom: {
              enabled: false,
            }
          },
          series: [],
          labels: [],
          noData: {
            text: 'Loading...'
          },
          plotOptions: {
            bar: {			
              dataLabels: {
                position: 'top', // top, center, bottom
              },
            }
          },
          yaxis: {
            min: 40000,
            tickAmount: 10,
            showForNullSeries: true,
            forceNiceScale: true,
            labels: {
              formatter: function (value) {
                return value.toLocaleString("en-US",{style:"currency", currency:"USD", minimumFractionDigits: 0});
              }
            }
          }
        }
      }
    }
````
[[https://github.com/sharmstr/MMM-ApexCharts/blob/master/.github/sampleJsonStacked.png|alt=sampleJsonStacked]]

