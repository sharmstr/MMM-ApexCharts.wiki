Mixed chart example with data fetched from JSON.  The data structure has keys for series and labels.  Monochrome is set to false and the color palette is set to palette3.

````javascript
{
  module: "MMM-ApexCharts",
  position: "top_left",
  header: "Sample Mixed Chart JSON",
  config: {
    chartID: 10,  // Important when more than one chart
    chartDataLabels: false,
    chartJsonInterval: 1000 * 60, // fetch JSON data every x seconds
    chartJsonFormat: 'labels',
    chartJsonLabelCatName: 'labels',
    chartJsonSeriesName: 'series',
    chartJsonUrl: 'http://my-json-server.typicode.com/sharmstr/MMM-ApexCharts/mixed',
    chartMonochrome: false,
    chartThemeMode: 'light',
    chartThemePalette: 'palette3',
    chartWidth: 500,
    chartConfig: {
      chart: {           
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
          columnWidth: '50%'
        }
      },
      stroke: {
        width: [0, 2, 5],
        curve: 'smooth'
      },
      markers: {
        size: 0
      },       
      xaxis: {
        type: 'datetime',
      },
      yaxis: {
        title: {
          text: 'Points',
        },
        min: 0
      },
      tooltip: {
        shared: true,
        intersect: false,
        y: {
          formatter: function (y) {
            if (typeof y !== "undefined") {
              return y.toFixed(0) + " points";
            }
            return y;       
          }
        }
      }
    }
  }
}

````

[[https://github.com/sharmstr/MMM-ApexCharts/blob/master/.github/sampleMultiple.png|alt=sampleMixed]]