# 京师校园 · 北师大海淀校区数字孪生校园（课程作业）— 静态部署

在线访问：<https://zeroone632.github.io/bnu-campus-digital-twin/>

本仓库只包含构建产物（`index.html` + `assets/` + MapLibre worker）与公开来源说明，用于免费静态托管；不包含原私有仓库的调研草稿、历史或个人资料。

> **课程作业声明**：本项目是北京师范大学本科课程作业，基于公开资料构建**示意数字孪生**，不是学校官方产品，也不是官方高精度实景/测绘模型。建筑位置/轮廓来自公开平面图近似矢量化；楼层、房间、状态、课程为程序模拟；WGS84 坐标为示意值，不可用于导航、测绘或应急决策。公开来源与边界见 [SOURCES.md](SOURCES.md)。

## 使用
- 直接打开首页；底部导航：首页 / 地图 / 课表 / 服务 / 我的。
- 地图：2D/3D 视图、图层（课表/AED/出入口）、点击建筑查看简介、下钻楼层、三维漫游；顶栏「建筑数据」可编辑建筑（本机 localStorage）。
- 路由为 hash 模式：`#/home`、`#/map`、`#/map?focus=b-j7`、`#/schedule`、`#/services`、`#/profile`。
- 课表、建筑覆盖、主题只保存在浏览器 localStorage，不上传。
- 需 WebGL（建议 Chrome/Edge/Safari）。
