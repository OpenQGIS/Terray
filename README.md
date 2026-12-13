# Terray

原生全平台 3D 高度场路径追踪渲染器（macOS Metal / Windows DX12 & Vulkan），专为 GIS 地形与高程数据（DEM）打造。

- **主页**：https://openqgis.github.io/Terray/
- **下载**：https://github.com/OpenQGIS/Terray/releases/latest

## 核心特性

- **极致轻量，零配置秒开**：Windows 绿色包仅 `4.1MB`、macOS 安装包仅 `4.8MB`，无需 Python / GDAL 环境，纯离线双击即用。
- **4.85GB 省级 DEM 极速预裁剪**：无需提前用 GIS 切图，软件内置 2D 山体阴影预裁剪，不爆内存。
- **四形态实时切换，零侧面拉丝**：支持 `方块 / 多边形 / 双线性 / 双三次` 4 种地形形态，不规则 NoData 边界自动干净镂空。
- **非线性高程拉伸与阶梯**：实时调节高程曲线，轻松压平低地或突出山脊起伏（并支持等高阶梯效果），GPU 零重建秒级响应。
- **支持贴图与电影镜头质感**：支持顶面正射影像贴图叠加，自带长焦压缩、物理光圈景深（DoF）与构图布局框，一键出“微缩沙盘”大片。
- **纯正射 GIS 导出 + 3D 模型闭环**：双栏实时预览导出，支持 `常规视图 / 纯正射 GIS / 3D 模型`；支持 `GeoTIFF / PNG / JPG`、NoData 透明通道与完整坐标系（EPSG / `.pgw` / `.jpw` + `.prj`）无缝回拖 QGIS / ArcGIS，并支持一键导出 `OBJ / PLY` 3D 模型。

## 预览

![True Ortho GIS Export](./shotscreen/0.2-beta/Snipaste_2026-12-13_13-08-39.png)
![QGIS Seamless Overlay](./shotscreen/0.2-beta/Snipaste_2026-12-13_13-21-29.png)
![Terray v0.2 Top-Down Ortho](./shotscreen/0.2-beta/Snipaste_2026-12-13_13-23-20.png)
![Terray Desktop Workbench](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-07-35.png)
![Streaming BigTIFF ROI Crop](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-28.png)
![Sichuan 12.5m DEM Render](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-51.png)
