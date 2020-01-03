## options

[百度 echarts options 官方配置文档](https://echarts.apache.org/zh/option.html#title)
```
// basic config
var options = {
    // 标题组件，包含主标题和副标题
    title: util.getTitle(data, config, type),
    // 提示框组件
    tooltip: util.getTooltip(data, config, type),
    // 图例组件, 图例组件展现了不同系列的标记(symbol)，颜色和名字。可以通过点击图例控制哪些系列不显示
    legend: util.getLegend(data, config, type),
    // 工具栏: 内置有导出图片，数据视图，动态类型切换，数据区域缩放，重置五个工具。
    toolbox: angular.extend({ show: false }, angular.isObject(config.toolbox) ? config.toolbox : {}),
    // 直角坐标系 grid 中的 x 轴
    xAxis: util.isHeatmapChart(type)? config.xAxis : [ angular.extend(util.getAxisTicks(data, config, type), xAxis) ],
    // 直角坐标系 grid 中的 y 轴
    yAxis: util.isHeatmapChart(type)? config.yAxis :[ yAxis ],
    // graphic 是原生图形元素组件
    graphic: config.graphic && (angular.isObject(config.graphic) || angular.isArray(config.graphic)) ? config.graphic : [],
    // 系列列表: 每个系列通过 type 决定自己的图表类型
    series: util.getSeries(data, config, type),
    // visualMap 是视觉映射组件
    visualMap: config.visualMap ? config.visualMap : null
};
```
