# 📚 Awesome Library — 开源仓库图书馆

[![Public Repo](https://img.shields.io/badge/Visibility-Public-2ea44f?style=flat-square)](https://github.com/shansuhao/awesome-library)
[![Curated Repos](https://img.shields.io/badge/收录项目-11-blue?style=flat-square)](#-馆藏书目总览)
[![PRs Welcome](https://img.shields.io/badge/欢迎投稿-PRs%20%26%20Issues-brightgreen?style=flat-square)](./CONTRIBUTING.md)

> 一个结构化的个人 & 开源 GitHub 仓库图书馆：按领域分架、标明**「做什么的」「有什么用」「实时热度」**并提供 **README 一键直达**，替代零散 Fork，让好项目沉淀为可检索、可协作的长期资产。

---

## 🧭 快速入口

- 📋 **[保存与分拣规则 (`CURATION_RULES.md`)](./CURATION_RULES.md)**：明确什么项目该入馆、什么该 Fork、如何分类与 4 步处理外部投稿。
- 🤝 **[投稿与协作指南 (`CONTRIBUTING.md`)](./CONTRIBUTING.md)**：欢迎推荐优质开源项目，支持 Issue 表单或 PR 提交。
- 🚀 **[推荐一个好项目（快速提交 Issue）](https://github.com/shansuhao/awesome-library/issues/new?template=submit-repo.yml)**：填表即可触发馆长分拣入库。
- 🗂️ **[结构化书目索引 (`catalog.json`)](./catalog.json)**：机器可读 JSON 清单，便于脚本与 AI Agent 检索/维护。

---

## 🔥 热度评级标准

| 热度等级 | 判定标准（参考 Stars 与社区活跃度） | 含义 |
| :---: | :--- | :--- |
| 🔥🔥🔥 **现象级** | `Stars ≥ 30,000` | 行业公认标杆或现象级开源知识资产 |
| 🔥🔥 **高热** | `5,000 ≤ Stars < 30,000` | 社区认可度高，工程参考或学习价值极强 |
| 🔥 **精选** | `1,000 ≤ Stars < 5,000` | 细分领域经典必看，口碑稳定 |
| 🌱 **小众实用** | `Stars < 1,000` | 特定教材配套、垂直细分或冷门宝藏 |

> 表格中的 Stars 徽章由 `shields.io` 实时拉取 GitHub 数据，无需手工维护即可查看最新热度。

---

## 📖 馆藏书目总览

**书架导航**：[1. 图形学与游戏开发](#1-图形学与游戏开发) · [2. Windows 桌面与系统编程](#2-windows-桌面与系统编程) · [3. 动手造轮子与 AI 工程](#3-动手造轮子与-ai-工程) · [4. 算法与数据结构](#4-算法与数据结构) · [5. 计算机专业课程与资料](#5-计算机专业课程与资料) · [6. 编程语言范例集](#6-编程语言范例集)

### 1. 图形学与游戏开发

| 项目 | 做什么的（核心定位） | 有什么用（核心价值与适用场景） | 热度（实时 Stars） | 快速跳转 |
| :--- | :--- | :--- | :---: | :---: |
| **[d3dcoder/d3d12book](https://github.com/d3dcoder/d3d12book)**<br>`C++` `DirectX 12` | 《Introduction to 3D Game Programming with DirectX 12》（龙书）官方配套源码仓库 | 学习现代图形管线、DX12 渲染器搭建、着色器与 PBR 实战的权威代码对照库 | 🔥 精选<br>![Stars](https://img.shields.io/github/stars/d3dcoder/d3d12book?style=flat-square&label=Stars) | [📖 README](https://github.com/d3dcoder/d3d12book#readme) |
| **[electronicarts/CnC_Remastered_Collection](https://github.com/electronicarts/CnC_Remastered_Collection)**<br>`C++` `RTS` | EA 官方开源的《命令与征服：重制版》底层核心代码 | 研读工业级经典 RTS 游戏架构、帧同步/寻路/单位状态机与 Mod 开发机制的稀缺一线源码 | 🔥🔥 高热<br>![Stars](https://img.shields.io/github/stars/electronicarts/CnC_Remastered_Collection?style=flat-square&label=Stars) | [📖 README](https://github.com/electronicarts/CnC_Remastered_Collection#readme) |

### 2. Windows 桌面与系统编程

| 项目 | 做什么的（核心定位） | 有什么用（核心价值与适用场景） | 热度（实时 Stars） | 快速跳转 |
| :--- | :--- | :--- | :---: | :---: |
| **[microsoft/Windows-classic-samples](https://github.com/microsoft/Windows-classic-samples)**<br>`C++` `Win32` | 微软官方维护的 Windows 经典桌面 API 完整示例合集 | 开发 Windows 原生桌面应用时，可直接查阅 Win32、Direct2D、DWM、Shell 交互与系统钩子的官方标准写法 | 🔥🔥 高热<br>![Stars](https://img.shields.io/github/stars/microsoft/Windows-classic-samples?style=flat-square&label=Stars) | [📖 README](https://github.com/microsoft/Windows-classic-samples#readme) |

### 3. 动手造轮子与 AI 工程

| 项目 | 做什么的（核心定位） | 有什么用（核心价值与适用场景） | 热度（实时 Stars） | 快速跳转 |
| :--- | :--- | :--- | :---: | :---: |
| **[codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)**<br>`Markdown` `系统原理` | 汇总从零手写数据库、操作系统、游戏引擎、编译器、Git、Docker 等经典系统的教程 | 打破“只会调 API”的瓶颈，通过亲手复刻底层轮子深入掌握计算机系统与架构本质 | 🔥🔥🔥 现象级<br>![Stars](https://img.shields.io/github/stars/codecrafters-io/build-your-own-x?style=flat-square&label=Stars) | [📖 README](https://github.com/codecrafters-io/build-your-own-x#readme) |
| **[dipakkr/awesome-ai-engineering](https://github.com/dipakkr/awesome-ai-engineering)**<br>`Markdown` `AI` `MCP` | 面向生产级 AI 工程的资源导航（涵盖 LLM、RAG、AI Agents、MCP、微调与评估；原名 `A-to-Z-Resources-for-Students`） | 快速检索 AI 工程技术栈、学习路线、开源框架与评测工具，省去全网翻找资料的时间 | 🔥🔥 高热<br>![Stars](https://img.shields.io/github/stars/dipakkr/awesome-ai-engineering?style=flat-square&label=Stars) | [📖 README](https://github.com/dipakkr/awesome-ai-engineering#readme) |

### 4. 算法与数据结构

| 项目 | 做什么的（核心定位） | 有什么用（核心价值与适用场景） | 热度（实时 Stars） | 快速跳转 |
| :--- | :--- | :--- | :---: | :---: |
| **[labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm)**<br>`Markdown` `算法` | 系统化总结 LeetCode 高频算法思维框架与解题套路的开源教程 | 备战算法面试与刷题提效，建立动态规划、回溯、二叉树、滑动窗口等通用解题模板 | 🔥🔥🔥 现象级<br>![Stars](https://img.shields.io/github/stars/labuladong/fucking-algorithm?style=flat-square&label=Stars) | [📖 README](https://github.com/labuladong/fucking-algorithm#readme) |
| **[Apprentice-lb/Data-Structures-and-Algorithm-Analysis-in-C](https://github.com/Apprentice-lb/Data-Structures-and-Algorithm-Analysis-in-C)**<br>`C` `教材习题` | 经典教材《数据结构与算法分析：C 语言描述（第 2 版）》课后习题解答 | 精读经典数据结构教材时作为 C 语言实现参考与思路核对 | 🌱 小众实用<br>![Stars](https://img.shields.io/github/stars/Apprentice-lb/Data-Structures-and-Algorithm-Analysis-in-C?style=flat-square&label=Stars) | [📖 README](https://github.com/Apprentice-lb/Data-Structures-and-Algorithm-Analysis-in-C#readme) |

### 5. 计算机专业课程与资料

| 项目 | 做什么的（核心定位） | 有什么用（核心价值与适用场景） | 热度（实时 Stars） | 快速跳转 |
| :--- | :--- | :--- | :---: | :---: |
| **[PKUanonym/REKCARC-TSC-UHT](https://github.com/PKUanonym/REKCARC-TSC-UHT)**<br>`HTML` `CS课程` | 清华大学计算机系核心课程攻略、实验指导与参考资料汇总 | 自学或补强操作系统、编译原理、计算机网络、体系结构等 CS 核心专业课的一站式参考库 | 🔥🔥🔥 现象级<br>![Stars](https://img.shields.io/github/stars/PKUanonym/REKCARC-TSC-UHT?style=flat-square&label=Stars) | [📖 README](https://github.com/PKUanonym/REKCARC-TSC-UHT#readme) |
| **[lib-pku/libpku](https://github.com/lib-pku/libpku)**<br>`TeX` `CS课程` | 北京大学相关课程讲义、笔记与资料民间整理库 | 查阅高校计算机与数理基础课程讲义、笔记和复习提纲 | 🔥🔥🔥 现象级<br>![Stars](https://img.shields.io/github/stars/lib-pku/libpku?style=flat-square&label=Stars) | [📖 README](https://github.com/lib-pku/libpku#readme) |

### 6. 编程语言范例集

| 项目 | 做什么的（核心定位） | 有什么用（核心价值与适用场景） | 热度（实时 Stars） | 快速跳转 |
| :--- | :--- | :--- | :---: | :---: |
| **[geekcomputers/Python](https://github.com/geekcomputers/Python)**<br>`Python` `脚本` | 收录数百个日常自动化与实用小工具的 Python 脚本示例集合 | 写脚本时快速查找现成代码片段（文件批处理、网络小工具、自动化任务等） | 🔥🔥🔥 现象级<br>![Stars](https://img.shields.io/github/stars/geekcomputers/Python?style=flat-square&label=Stars) | [📖 README](https://github.com/geekcomputers/Python#readme) |
| **[Mzzopublic/C](https://github.com/Mzzopublic/C)**<br>`C` `基础` | C 语言基础语法与典型练习题代码合集 | C 语言入门巩固、指针与内存基础练习参考 | 🔥 精选<br>![Stars](https://img.shields.io/github/stars/Mzzopublic/C?style=flat-square&label=Stars) | [📖 README](https://github.com/Mzzopublic/C#readme) |

---

## ⚡ 保存与分拣速览（TL;DR）

| 你的目的 | 应该怎么做 |
| :--- | :--- |
| 只是觉得不错、顺手收藏 | 在原仓点 **Star** |
| 值得长期查阅、有明确复用/学习价值 | **收录进本图书馆**（更新 `README.md` + `catalog.json`） |
| 需要改源码、提 PR 或独立二次开发 | **Fork 到个人账号**，PR 合入或开发结束后评估清理 |

完整分拣流程、分类扩充机制与外部投稿处理 SOP 请见 👉 **[`CURATION_RULES.md`](./CURATION_RULES.md)**。
