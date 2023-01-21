Multiple charts on mirror.  The important thing to note here is the unique chartID option for each chart.
````javascript
{
  module: "MMM-ApexCharts",
  position: "top_center",
  header: "Sample Chart D",
  config: {
    chartID: 1,  // Important when more than one chart
    chartMonochrome: false,
    chartDataLabels: false,
    chartConfig: {
      chart: {
        type: 'donut'
      },
      series: [44, 55, 41, 17, 15],
      labels: ["Comedy", "Action", "SciFi", "Drama", "Horror"]
    }
  }
},
{
  module: "MMM-ApexCharts",
  position: "top_center",
  header: "Sample Chart E",
  config: {
    chartDataLabels: false,
    chartHeight: 200,
    chartID: 2, // Important when more than one chart
    chartMonochromeColor: '#ffffff',
    chartConfig: {          
      series: [{
        name: "Desktops",
        data: [10, 41, 35, 51, 49, 62, 69, 91, 148]
      }],
      chart: {
        type: 'line',
        zoom: {
          enabled: false
        }
      },
      grid: {
        row: {
          colors: ['#dddddd', 'transparent'], // takes an array which will be repeated on columns
          opacity: 0.1
        },
      },
      xaxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep'],
      }          
    }
  }
},
{
  module: "MMM-ApexCharts",
  position: "top_center",
  header: "Sample Chart F",
  config: {
    chartID: 3, // Important when more than one chart
    chartDataLabels: false,
    chartWidth: 500,
    chartConfig: {
      chart: {
        type: 'bar'
      },
      plotOptions: {
        bar: {
          horizontal: false,
          columnWidth: '55%',
          endingShape: 'rounded'
        }
      },
      series: [{
        name: 'Net Profit',
        data: [44, 55, 57, 56, 61, 58, 63, 60, 66]
      }, {
        name: 'Revenue',
        data: [76, 85, 101, 98, 87, 105, 91, 114, 94]
      }, {
        name: 'Free Cash Flow',
        data: [35, 41, 36, 26, 45, 48, 52, 53, 41]
      }],
      xaxis: {
        categories: ['Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct'],
      },
    }
  }
}
````
[[https://github.com/sharmstr/MMM-ApexCharts/blob/master/.github/sampleMultiple.png|alt=sampleMultiple]]