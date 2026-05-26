# Particle Text Core

> **EN** · Canvas particle text effects — decompose images into colored particles that assemble into interactive typography. Scatter, stream-print & live per-character rendering. Zero deps · TypeScript · ESM/UMD  
> **中文** · Canvas 粒子文字特效库 — 将图片拆解为彩色粒子，汇聚成可交互文字动效。支持交互散射、流式印刷、逐字实时渲染。零依赖 · TypeScript · ESM/UMD

[English](#english) | [中文](#中文)

---

## 中文

轻量、框架无关的 Canvas 粒子文字库。将图片像素采样为彩色粒子，再汇聚成可交互的文字动效——适用于创意编程、落地页视觉、照片变文字等场景。

**npm 简介：** Canvas 粒子文字特效库，图片拆解 → 粒子汇聚 → 交互文字。支持散射排斥、流式印刷、逐字实时渲染，兼容中文输入法。

### 在线演示

推送代码并启用 GitHub Pages 后，Demo 地址为：

```
https://<你的用户名>.github.io/<仓库名>/
```

### 特性

- **交互散射** — 粒子从图片采样颜色，鼠标靠近时产生排斥力
- **流式印刷（整句）** — 左侧完整照片，粒子逐粒飞出填充右侧文字
- **实时流式（逐字）** — 每输入一个字，对应粒子立即从照片飞出（支持中文 IME）
- 零运行时依赖，TypeScript 编写，支持 ESM / UMD

### 安装

```bash
npm install particle-text-core
```

> 发布到 npm 前，请先在 [npmjs.com](https://www.npmjs.com/) 注册账号，并确认包名 `particle-text-core` 未被占用。若已被占用，请在 `package.json` 中修改 `name` 字段。

### 快速上手

```html
<canvas id="canvas" width="800" height="500"></canvas>
<script type="module">
  import { ParticleTextEffect } from 'particle-text-core';

  const canvas = document.getElementById('canvas');
  const effect = new ParticleTextEffect(canvas, {
    gap: 4,
    fontSize: 120,
    renderMode: 'live-stream', // 'interactive' | 'stream-print' | 'live-stream'
  });

  const img = new Image();
  img.onload = () => effect.start('HELLO WORLD', img);
  img.src = '/your-photo.jpg';
</script>
```

### API 概览

| 类 / 方法 | 说明 |
|-----------|------|
| `ParticleTextEffect` | 高级封装，一行启动动画 |
| `effect.start(text, image?)` | 采样并启动渲染 |
| `effect.syncToText(text, opts?)` | 实时流式模式：字素级增量同步 |
| `effect.appendCharacter(char)` | 实时流式：追加单字 |
| `effect.getStats()` | 获取粒子池用量统计 |
| `ParticleGenerator` | 底层采样器 |
| `ParticleRenderer` | 底层渲染循环 |

### 配置项

```typescript
interface Config {
  gap: number;              // 采样步长，默认 4
  fontSize: number;         // 字号，默认 120
  fontFamily: string;       // 字体
  mouseRadius: number;      // 鼠标排斥半径
  easing: number;           // 缓动系数
  renderMode: RenderMode;   // 渲染模式
  splitRatio: number;       // 左右分栏比例（流式模式）
  streamInterval: number;   // 粒子发射间隔 (ms)
  streamDuration: number;   // 单颗粒飞行时长 (ms)
  letterSpacing: number;    // 字间距
}
```

### 本地开发

```bash
git clone https://github.com/<你的用户名>/particle-text-core.git
cd particle-text-core
npm install
npm run dev          # 启动 Demo，http://localhost:5173
npm run build:lib    # 构建 npm 包 → dist/
npm run build:demo   # 构建静态 Demo → dist-demo/
npm run preview      # 预览打包后的 Demo
```

### 发布指南

#### 1. 推送到 GitHub

```bash
# 在项目根目录
git init
git add .
git commit -m "feat: init particle text core library and demo"

# 在 GitHub 新建空仓库（不要勾选 README），复制仓库地址
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

#### 2. 部署 GitHub Pages（在线 Demo）

项目已包含 `.github/workflows/deploy.yml`，推送 `main` 分支后会自动：

1. 执行 `npm install && npm run build:demo`
2. 将 `dist-demo/` 部署到 `gh-pages` 分支

**首次启用 Pages：**

1. 打开 GitHub 仓库 → **Settings** → **Pages**
2. **Source** 选择 **Deploy from a branch**
3. **Branch** 选 `gh-pages` / `/ (root)`，保存
4. 等待 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

> 若 Actions 报错，检查 **Settings → Actions → General** 是否允许 Workflow 写入权限。

#### 3. 发布到 npm

```bash
# 1. 登录 npm（首次）
npm login

# 2. 构建库
npm run build:lib

# 3. 检查将要发布的文件
npm pack --dry-run

# 4. 发布（公开包）
npm publish --access public

# 后续更新版本
npm version patch   # 或 minor / major
npm publish --access public
```

> `package.json` 已配置 `prepublishOnly` 自动构建，`files` 仅包含 `dist/`。

---

## English

A lightweight, framework-agnostic Canvas particle typography library. Sample colors from any image, explode them into particles, and assemble interactive text effects — ideal for creative coding, hero sections, and photo-to-text visuals.

**npm tagline:** Canvas particle text effects — image → particles → interactive typography. Scatter repulsion, stream-print, and live per-character modes with CJK IME support.

### Live Demo

After pushing to GitHub and enabling Pages:

```
https://<your-username>.github.io/<repo-name>/
```

### Features

- **Interactive scatter** — Particles sample colors from an image; mouse repulsion
- **Stream print (full text)** — Full photo on the left; particles fly out to form text on the right
- **Live stream (per character)** — Each keystroke triggers particles for that character (CJK IME supported)
- Zero runtime dependencies, written in TypeScript, ESM / UMD builds

### Install

```bash
npm install particle-text-core
```

> Register at [npmjs.com](https://www.npmjs.com/) first. If the name `particle-text-core` is taken, change the `name` field in `package.json`.

### Quick Start

```html
<canvas id="canvas" width="800" height="500"></canvas>
<script type="module">
  import { ParticleTextEffect } from 'particle-text-core';

  const canvas = document.getElementById('canvas');
  const effect = new ParticleTextEffect(canvas, {
    gap: 4,
    fontSize: 120,
    renderMode: 'live-stream',
  });

  const img = new Image();
  img.onload = () => effect.start('HELLO WORLD', img);
  img.src = '/your-photo.jpg';
</script>
```

### API Overview

| Class / Method | Description |
|----------------|-------------|
| `ParticleTextEffect` | High-level wrapper |
| `effect.start(text, image?)` | Sample and start animation |
| `effect.syncToText(text, opts?)` | Live stream: grapheme-level sync |
| `effect.appendCharacter(char)` | Live stream: append one character |
| `effect.getStats()` | Particle pool usage stats |
| `ParticleGenerator` | Low-level sampler |
| `ParticleRenderer` | Low-level render loop |

### Configuration

See the Chinese section above for the full `Config` interface.

### Local Development

```bash
git clone https://github.com/<your-username>/particle-text-core.git
cd particle-text-core
npm install
npm run dev          # Demo at http://localhost:5173
npm run build:lib    # Library build → dist/
npm run build:demo   # Static demo → dist-demo/
npm run preview      # Preview production demo
```

### Publishing Guide

#### 1. Push to GitHub

```bash
git init
git add .
git commit -m "feat: init particle text core library and demo"

# Create an empty repo on GitHub, then:
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

#### 2. Deploy GitHub Pages

The repo includes `.github/workflows/deploy.yml`. On every push to `main`:

1. Runs `npm install && npm run build:demo`
2. Deploys `dist-demo/` to the `gh-pages` branch

**Enable Pages (first time):**

1. Repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `gh-pages` / `/ (root)`
4. Visit `https://<username>.github.io/<repo-name>/`

#### 3. Publish to npm

```bash
npm login
npm run build:lib
npm pack --dry-run
npm publish --access public

# Subsequent releases
npm version patch
npm publish --access public
```

---

## License

MIT
