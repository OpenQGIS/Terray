# Terray

原生全平台 3D 高度场路径追踪渲染器（macOS Metal / Windows Vulkan & DX12），专为 GIS 地形与高程数据（DEM）打造。

- **官网**：https://openqgis.github.io/Terray/
- **下载（v0.4.0）**：https://github.com/OpenQGIS/Terray/releases/latest

![Terray 1.0 3D Path-Traced Terrain Workbench & Scene Gallery](./shotscreen/1.0/Snipaste_2026-12-31_13-26-44.png)

## 核心功能

### 1. 全能渲染导出：视口渲染 / 地理正射 / 3D 模型
双栏实时预览导出窗，支持 **视口渲染 / 地理正射 / 3D 模型** 三大模式；支持 `PNG / JPEG / TIFF`（最高支持 **16K** 超清输出）、透明背景、地面投影、法向图、16-bit 深度图、可视化采样画质（`32–512 SPP`）及一键导出 `OBJ / PLY` 3D 模型。

![Terray 1.0 Multi-Mode Export](./shotscreen/1.0/Snipaste_2026-12-31_13-27-53.png)

### 2. 内置运镜动画与 1080p MP4 视频导出
右侧「运镜动画」面板支持 **360° 环绕** 等自动相机/太阳动画轨迹预设、自由时长与 `24 / 30 / 60 fps` 帧率切换，支持实时预览并一键导出 `1080p MP4` 地形展示视频。

![Terray 1.0 Camera Animation & MP4 Video Export](./shotscreen/1.0/Snipaste_2026-12-31_13-25-24.png)

### 3. 深浅双主题、中英双语与 GPU 性能检测（8K / 16K 解锁）
内置「设置与帮助」面板，支持简体中文 / English、深色暗调 / 浅色明亮双主题、`90%–140%` 界面缩放与场景画册平滑切换动画；开箱默认 **4K** 安全模式，通过内置 GPU 性能检测可一键安全解锁至最高 **16K** 性能模式。

![Terray 1.0 Settings & 16K Performance Mode](./shotscreen/1.0/Snipaste_2026-12-31_13-26-14.png)

### 4. GIS 双向坐标闭环，无缝回拖 QGIS / ArcGIS
导出的纯正射结果自动写入完整地理坐标（GeoTIFF 标签 / `.pgw` / `.jpw` + `.prj`），直接拖回 QGIS / ArcGIS 与矢量边界及底图严丝合缝。

![Seamless GIS Overlay in QGIS](./shotscreen/0.2-beta/Snipaste_2026-12-13_13-21-29.png)

### 5. 4.85GB 省级 DEM 极速预裁剪 · 最高支持 16K 输入与导出
无需提前用 GIS 切图，内置 2D 山体阴影预裁剪窗，支持局部原生高精度与全幅抽稀自由切换，自动镂空不规则 NoData 边界；开箱默认 **4K** 安全模式，在设置中通过 GPU 性能检测可一键解锁至最高 **16K** 地形输入与导出（带超时/崩溃自动回退 4K 保护）。

![Streaming BigTIFF 2D ROI Pre-Crop](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-08-28.png)

### 6. 多场景画册 · 四形态实时切换 · 非线性高程曲线与布局框
- **极致轻量，零配置秒开**：macOS 安装包仅 `5.1MB`（Windows `4.4MB`），无需 Python / GDAL 环境，纯离线双击即用；支持界面自由缩放（`90%–140%`）与多档显卡自适应。
- **工程持久化与自由调色（v0.4.0）**：支持 `.terray` 工程文件与 `.terray-preset` 光影预设保存/打开、2–16 色标渐变编辑器与色带/单色白模一键切换、自然/棚拍/暖金/冷调光影色调与自定义基座侧壁配色。
- **四形态实时切换，零侧面拉丝**：`方块 / 多边形 / 双线性 / 双三次` 4 种地形形态，独立隔离底座四壁。
- **非线性高程拉伸与阶梯**：实时调节高程曲线与等高阶梯，GPU 零重建秒级响应。
- **贴图与镜头质感**：支持顶面正射影像贴图叠加、长焦压缩、物理光圈景深（DoF）、视口实时降噪与构图布局框。

![Terray Top-Down Ortho & Layout Frame](./shotscreen/0.2-beta/Snipaste_2026-12-13_13-23-20.png)
![Terray 3D Diorama Workbench](./shotscreen/0.1-beta/Snipaste_2026-12-12_22-07-35.png)
