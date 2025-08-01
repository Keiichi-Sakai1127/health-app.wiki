Welcome to the health-app wiki!
const colors = ['#91CC75', '#EE6666'];
option = {
  color: colors,
  tooltip: {
    trigger: 'axis',
  },
  legend: {
    data: ['weight', 'fatRate']
  },
  xAxis: [
    {
      type: 'category',
      axisTick: {
        alignWithLabel: true
      },
      axisLine: {
        show: true,
        lineStyle: {
          color: colors[0]
        }
      },
      splitLine: {
        show: true
      },
      // prettier-ignore
      data: ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '1', '12']
    }
  ],
  yAxis: [
    {
      type: 'value',
      name: '体重',
      position: 'left',
      scale: true,
      alignTicks: true,
      axisLine: {
        show: true,
        lineStyle: {
          color: colors[0]
        }
      },
      axisLabel: {
        formatter: '{value} kg'
      },
      splitLine: {
        show: false
      },
    },
    {
      type: 'value',
      name: '体脂肪率',
      position: 'right',
      scale: true,
      alignTicks: true,
      axisLine: {
        show: true,
        lineStyle: {
          color: colors[1]
        }
      },
      axisLabel: {
        formatter: '{value} %'
      },
      splitLine: {
        show: false
      },
    }
  ],
  series: [
    {
      name: 'weight',
      type: 'line',
      data: [
        62.0, 64.9, 67.0, 53.2, 55.6, 76.7, 55.6, 62.2, 52.6, 53.0, 56.4, 63.3
      ]
    },
    {
      name: 'fatRate',
      type: 'line',
      yAxisIndex: 1,
      data: [12.0, 12.2, 13.3, 14.5, 16.3, 10.2, 20.3, 23.4, 23.0, 16.5, 12.0, 16.2]
    }
  ]
};