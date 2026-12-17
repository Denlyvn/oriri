# CICADA (知了) — 文化感知多模型翻译引擎

> ORIRI 知了 · CICADA 双模型翻译系统 | MarianMT + JIT Pipeline

CICADA 是一个面向文化感知的双引擎翻译工具，采用 **MarianMT 机器翻译 + JIT 动态流水线**，结合 LLM 矫正确保翻译质量。内置词源图谱、平台记忆、范式解析等高级特性，支持中/英/日/韩/法/德/俄多语互译。

---

## 架构概览

```
CICADA 动态模型
├── 词源解析 (Etymon)       — 词语起源追溯与 SVG 图谱可视化
├── 文化意群 (Cultural)      — 文化语境差异识别与适配
└── 范式隐喻 (Paradigm)      — 语义范式转换与隐喻映射

翻译引擎 (三模式可切换)
├── MarianMT-HTTP  — Google Translate API (轻量快速)
├── MyMemory       — 社区翻译记忆库 (离线友好)
├── LibreTranslate — 自托管翻译服务
└── LLM 矫正层     — DeepSeek/MiMo/MiniMax 多模型可选
```

---

## 功能特性

| 模块 | 说明 |
|------|------|
| 三引擎翻译 | MarianMT / MyMemory / LibreTranslate 一键切换 |
| LLM 二次矫正 | 翻译后自动抛光，支持 DeepSeek/MiMo/MiniMax |
| 词源图谱 | LLM 驱动的单词词源 SVG 可视化 |
| 平台记忆 | localStorage 持久化翻译记录 (上限 1000 条) |
| 反向翻译校验 | 自动回译检测语义漂移 |
| 范式差异识别 | 未命中词源时自动降级范式分析 |
| API 配置面板 | 点击齿轮图标自定义 API Key |

---

## 快速开始

```bash
# 1. 克隆项目
git clone https://github.com/Denlyvn/oriri.git
cd oriri

# 2. 直接打开
start index.html   # Windows（macOS 用 open，Linux 用 xdg-open）
# 或用任意 HTTP 服务器
python -m http.server 8080
```

无需构建、无需 `npm install`，纯静态 HTML 文件，开箱即用。

---

## API 配置

打开页面后点击右上角齿轮图标配置：

| 模式 | 需要 Key |
|------|----------|
| Google Translate (MarianMT) | 无需 |
| MyMemory | 无需 |
| LibreTranslate | 可选 (自托管地址) |
| LLM 矫正 | 需 DeepSeek/MiMo/MiniMax API Key |

---

## 浏览器支持

Chrome / Edge / Firefox / Safari 最新版

---

## 许可

MIT License · © 2026 Dengyuan Xie (谢登元)

项目主页：https://oriri.online
