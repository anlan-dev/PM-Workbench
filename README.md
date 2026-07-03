# PM 产品工作台 (PM Workbench)

> 面向产品经理的单文件全栈工作台应用 — 无需服务器、无需数据库、无需构建工具，打开即用。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-5.0-red.svg)](#)

## 快速开始

```bash
# 方式一：直接打开
双击 index.html

# 方式二：本地服务器
python -m http.server 8080     # Python 3
# 或
npx serve .                    # Node.js
```

然后浏览器访问 `http://localhost:8080`

## 项目概述

产品经理日常工作涉及大量信息管理（需求、待办、会议、竞品、OKR），这些信息通常散落在 Notion、飞书、Excel、聊天记录等不同工具中，缺乏统一视图。**PM 工作台**将这些核心工作流整合到一个自包含的 HTML 文件中。

### 技术架构

- **单文件 SPA**：单一 `index.html`，零依赖，零构建
- **数据存储**：浏览器 `localStorage`（JSON 序列化）
- **UI 框架**：原生 HTML5 + CSS3 + Vanilla JavaScript
- **设计体系**：Bauhaus 风格（红·黄·蓝·黑 四色系统）+ 5 套可选皮肤

### 功能模块

| 分类 | 模块 | 说明 |
|------|------|------|
| **执行** | 今天做什么 | 站会要点 + AI 建议 + 待办清单 |
| | 优先级决策 | P0-P3 四级 backlog |
| | 进度风险 | 开发任务看板 + 风险评估 |
| | 会议纪要 | 会议记录 + 行内待跟进 checkbox |
| **思考** | 产品思考 | 决策三问 + PM 规范体系 + 需求拆分框架 + 原型验证 |
| | 评审工具 | 定价模拟 + 自查清单 + 评审规范 |
| **参考** | 产品健康 | 产品矩阵 + 发布路线图 |
| | PRD 版本树 | PRD 文档管理 |
| | AI 助理 | Prompt 搜索库 + 自检清单 |
| **着陆** | 项目档案 | 全景快照 + 干系人地图 + 术语表 + 历史决策 + Landing 清单 + 风险登记册 |
| **洞察** | 竞品分析 | 竞品更新登记 + 功能对比矩阵 |
| | 用户之声 | 反馈条目 + 来源过滤 |
| **目标** | OKR 对齐 | 目标 + KR + 进度条可视化 |
| **文档** | 文档中心 | 项目概述 / 设计规范 / 开发日志 / 测试报告 / 部署运维 |

## 部署

### GitHub Pages（推荐）

1. Fork 或 Push 本仓库到 GitHub
2. Settings → Pages → Source: `main` branch, root folder
3. 等待部署完成，访问 `https://你的用户名.github.io/pm-workbench/`

### 其他方式

- **Vercel / Netlify**：直接导入仓库，自动部署
- **内网服务器**：将 `index.html` 放到任意 HTTP 服务器根目录
- **本地使用**：直接双击打开

## 数据备份

- 点击「导出」按钮 → 下载 JSON 备份文件
- 点击「导入」按钮 → 恢复数据
- 数据存储在浏览器 `localStorage`，清除浏览器数据会丢失，**请定期导出备份**

## 浏览器兼容

| Chrome 90+ | Edge 90+ | Firefox 90+ | Safari 15+ | 移动端 |
|------------|----------|-------------|------------|--------|
| ✅ | ✅ | ✅ | ⚠️ | ⚠️ |

## 项目文档

完整文档见 [PM工作台_项目文档.md](./PM工作台_项目文档.md)

## License

MIT
