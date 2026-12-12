# Terray

**Terray** — 原生全平台 3D 高度场路径追踪渲染器（macOS Metal / Windows DX12 & Vulkan），专为 GIS 地形与高程数据（DEM）打造。

本仓库用于 **Terray** 的公开分发（GitHub Releases）与极简官网主页（GitHub Pages）。

## 启用 GitHub Pages

1. 将本仓库推送到 GitHub：`https://github.com/OpenQGIS/Terray.git`。
2. 打开仓库 **Settings → Pages**。
3. **Source** 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存后即可通过 `https://openqgis.github.io/Terray/` 访问。

## 自定义配置

- **仓库与下载链接**：编辑 [index.html](./index.html) 底部 `<script>` 中的 `CONFIG.githubRepo`（当前已配置为 `OpenQGIS/Terray`），所有下载按钮与 GitHub 链接会自动指向对应仓库的 Releases。
- **替换渲染预览图**：将实际渲染截图命名为 `01.png`、`02.png`、`03.png` 放入 `assets/gallery/` 目录，刷新页面即可自动替换内置占位图（也可在 `CONFIG.gallery` 中增减条目）。
- **更新版本号与日志**：直接编辑 `index.html` 中的版本号标签与 `#changelog` 区块即可。

## 目录结构

```text
.
├── index.html          # 极简介绍页（支持中/英双语切换）
├── style.css           # 轻量样式表
├── README.md           # 仓库说明
└── assets/
    ├── terray.svg      # 应用矢量图标
    ├── icon.png        # 应用图标
    └── gallery/        # 放渲染截图（01.png, 02.png, 03.png ...）
```
