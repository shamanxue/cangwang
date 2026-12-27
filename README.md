# 仓网规划决策平台

[打开在线平台](https://shamanxue.github.io/cangwang/)

使用内置演示订单，或下载 CSV 模板填写订单和高德坐标（GCJ-02）。调整车辆与仓库参数后，可在地图上点选候选仓、对比方案并导出 CSV。

导入的订单在浏览器中计算，刷新页面后恢复演示数据。地图使用 [OpenStreetMap](https://www.openstreetmap.org/copyright) 在线底图，显示时用 gcoord 转换坐标。里程和时长优先使用原有路程矩阵，缺失的路段按原模型估算。

页面和脚本直接由 GitHub Pages 托管。地图依赖 maptalks 和 gcoord，相关许可见 vendor 目录。
