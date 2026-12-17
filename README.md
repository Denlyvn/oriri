# CICADA (知了) — 文化感知多模型翻译引擎

> ORIRI 知了 · CICADA 双模型翻译系统 | MarianMT + JIT Pipeline

CICADA 是一个面向文化感知的双引擎翻译工具，采用 **MarianMT 机器译 + JIT 动态流水线**，结合 LLM 矫正确保翻译质量。内置词源图谱、平台记忆、范式解析等高级特性，支持中/英/日/韩/法/德/俄多语互译。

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
├── LibreTranslate — 自托管(1 自托管翻译服务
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

## 适用范围与已知局限（Scope & Known Limitations）

本仓库是论文 *Etymologically Grounded Machine Translation with Cultural Paradigm Transfer*（Dengyuan Xie, 2026）的可运行前端实现。为避免过度声称，以下限制如实披露：

**1. 没有人工干预环节（no human-in-the-loop intervention）**

流水线当前是全自动的：词源分解、文化意群识别、范式转换、LLM 矫正均由系统完成，不提供译者在回路中的确认、修正或否决接口。用户修正词条并持久化回索引的机制（user-in-the-loop etymological correction）属于计划中的后续工作，本版本未实现。因此本系统适合作为**翻译辅助**（human-in-the-loop translation assistance 场景中被人工把关的一环），而不能被当作可替代人工审校的成品译文来源。

**2. 行为层面的充分性尚未被验证（behavioral adequacy not established）**

现有证据全部来自离线评测（BLEU / BERTScore / Cultural Accuracy 与 LLM-as-Judge 交叉验证），没有真实使用场景下的行为学证据——即没有测量译者在实际工作流中借助本系统后的产出质量、耗时与信任度变化。"文化准确率显著优于基线"不等于"人机协作行为充分"，二者之间缺少实验支撑。此外：

| 未完成项 | 现状 |
|---|---|
| 人工评估样本量 | 每语言对 n=50、2 名标注者，对类别级显著性检验仍 underpowered；需 ≥200 句、≥3 名双语专家并报告 Fleiss' κ |
| 测试集来源 | 2,000 条中文句与 500 条日语句由 DeepSeek API 生成，存在预训练泄漏与分布偏移风险，多模型交叉验证不能消除；结论不外推到自然/人工编撰语料 |
| 语言覆盖 | 仅 ZH↔EN 与 JA↔EN 经过端到端评测；其余声明的语言为概念性设计，未验证 |
| 模块消融 | 仅有聚合级指标，缺少逐句分数的配对显著性检验 |

**3. 不适用的场景**

不宜用于以 BLEU 为主导目标的翻译任务（新闻、技术文档、法规等）。本系统的价值主张仅限文化忠实度与词源可解释性优先的场景：文化传承、文学翻译、语言教学、人机协作翻译辅助。CA 的重要性不高于 BLEU 时，请使用标准 NMT 引擎。

完整评测协议、标注指南、一致性分析与上述局限的原文论证见论文手稿及其补充材料。

---

## 许可

MIT License · © 2026 Dengyuan Xie (谢登元)

项目主页：https://oriri.online
