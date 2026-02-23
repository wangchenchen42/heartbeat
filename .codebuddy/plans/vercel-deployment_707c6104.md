---
name: vercel-deployment
overview: 将单文件 HTML 项目转换为标准 Vercel 静态站点结构，包含 public 文件夹和 vercel.json 配置。
todos:
  - id: create-public-folder
    content: 创建 public 文件夹
    status: completed
  - id: move-rename-file
    content: 将 code 文件移动并重命名为 public/index.html
    status: completed
    dependencies:
      - create-public-folder
  - id: create-vercel-config
    content: 创建 vercel.json 配置文件
    status: completed
  - id: create-readme
    content: 创建 README.md 项目说明
    status: completed
  - id: delete-old-file
    content: 删除原始 code 文件
    status: completed
    dependencies:
      - move-rename-file
---

## 用户需求

将现有的 3D 运动与心率监测项目部署到 Vercel。

## 产品概述

一个单页面 HTML 应用，使用 Three.js 实现 5 种运动模式的 3D 可视化，配合心率监测粒子动画。

## 核心功能

- 创建标准的 Vercel 静态站点项目结构
- 重命名并组织源文件
- 添加 Vercel 配置文件

## 技术栈

- **前端框架**: 纯静态 HTML（无需构建）
- **3D 渲染**: Three.js (CDN 引入)
- **样式**: Tailwind CSS (CDN 引入)
- **部署平台**: Vercel 静态托管

## 实现方案

采用 Vercel 标准静态站点部署方式。由于项目使用 CDN 引入所有依赖（Three.js、Tailwind CSS），无需任何构建步骤，直接部署即可。

## 目录结构

```
heartbeat-s/
├── public/
│   └── index.html          # 主文件（从 code 移动而来）
├── vercel.json              # Vercel 部署配置
└── README.md                # 项目说明
```

## 部署步骤

1. 用户将项目推送到 GitHub 仓库
2. 在 Vercel 中导入 GitHub 仓库
3. Vercel 自动检测静态站点并部署