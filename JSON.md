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
Fetching chart data from JSON API
````javascript
{
  module: "MMM-ApexCharts",
  position: "top_center",
  header: "Sample Chart JSON",
  config: {
    chartID: 2,  // Important when more than one chart
    chartInterval: 1000 * 60, // fetch JSON data every x milliseconds
    chartDataLabels: false,
    chartJsonSeriesFormat: 'paired',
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
      chartInterval: 1000 * 60, // fetch JSON data every x seconds
      chartDataLabels: false,
      chartJsonSeriesFormat: 'stacked',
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

