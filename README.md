# Terray

原生全平台 3D 高度场路径追踪渲染器（macOS Metal / Windows DX12 & Vulkan），专为 GIS 地形与高程数据（DEM）打造。

- **主页**：https://openqgis.github.io/Terray/
- **下载**：https://github.com/OpenQGIS/Terray/releases/latest

## 核心特性

- **极致轻量，配置秒开**：macOS 安装包仅 `4.8MB`，无需 Python / GDAL 环境，纯离线双击即用。
- **4.85GB 省级 DEM 极速预裁剪**：无需数据裁剪，软件支持预裁剪，不爆内存。
- **零侧面拉丝**：`方块 / 多边形 / 双线性 / 双三次` 4 种形态实时切换，不规则 NoData 边界自动干净镂空。
- **支持贴图提升质感**：支持顶面正射影像贴图叠加。
- **GIS 双向坐标闭环 + 3D 模型导出**：输入/输出全支持 `GeoTIFF / PNG / JPG`，轴测顶视图自带地理坐标（GeoTIFF 标签 / `.pgw` / `.jpw` + `.prj`）无缝回拖 QGIS / ArcGIS，并支持一键导出 `OBJ / PLY` 3D 模型。

## 预览

![Terray Desktop Workbench](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-07-35.png)
![Streaming BigTIFF ROI Crop](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-28.png)
![Sichuan 12.5m DEM Render](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-51.png)
