Pie chart with default options:
````javascript
{
  module: "MMM-ApexCharts",
  position: "top_center",
  header: "Sample Chart A",
  config: {
    chartConfig: {
      chart: {
        type: 'pie'
      },
      series: [44, 55, 13, 43, 22],
      labels: ['Team A', 'Team B', 'Team C', 'Team D', 'Team E']
     }
  }
}
````
[[https://github.com/sharmstr/MMM-ApexCharts/blob/master/.github/sampleA.png|alt=sampleA]]

Same pie chart with custom options:
````javascript
{
  module: "MMM-ApexCharts",
  position: "top_center",
  header: "Sample Chart B",
  config: {
    chartMonochrome: false,  // Disabled monochrome coloring
    chartDataLabels: false,  // Removed data point lables
    chartConfig: {
    chart: {
      type: 'pie'
    },
    series: [44, 55, 13, 43, 22],
      labels: ['Team A', 'Team B', 'Team C', 'Team D', 'Team E']
     }
  }
}
````
[[https://github.com/sharmstr/MMM-ApexCharts/blob/master/.github/sampleB.png|alt=sampleB]]