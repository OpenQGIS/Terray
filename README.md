# Terray

原生全平台 3D 高度场路径追踪渲染器（macOS Metal / Windows DX12 & Vulkan），专为 GIS 地形与高程数据（DEM）打造。

- **主页**：https://openqgis.github.io/Terray/
- **下载**：https://github.com/OpenQGIS/Terray/releases/latest

## 核心特性

- 原生 GPU 路径追踪引擎（`Metal` / `DX12` / `Vulkan`，基于 `wgpu`），单文件体量约 18 MB，纯离线运行。
- 流式读取超大 GeoTIFF / BigTIFF（实测 4.85 GB 省级 12.5m DEM 毫秒级概览与 2D 框选裁剪），同时支持 PNG / JPG 高程图。
- 4 种表面几何形态：`方块 (Voxel)`、`多边形 (Polygon)`、`双线性 (Bilinear)`、`双三次 (Bicubic)`；支持不规则 NoData 边界镂空与独立隔离底座。
- 物理天空、NEE 软阴影、多反弹 GI、山谷暗部补光、透视/轴测切换、景深（DoF）及顶面正射影像贴图叠加（侧面零拉丝）。
- 内置 3D ViewCube 视角方块、底部多场景画册与高清 PNG 渲染导出。

## 预览

![Sichuan 12.5m DEM Render](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-51.png)
![Streaming BigTIFF ROI Crop](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-28.png)
![Terray Desktop Workbench](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-07-35.png)
