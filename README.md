# 🔍 全能搜 (OmniSearch)

<p align="center">
  <b>零依赖 · 全网聚合 · 全Agent通用</b><br>
  <sub>覆盖 100+ 搜索引擎 · 网页/购物/职位/学术/新闻/图片/视频/地图/旅行/应用 · 内容提取/爬取/深度研究</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/agents-55+-blue" alt="55+ Agents">
  <img src="https://img.shields.io/badge/search_engines-100+-green" alt="100+ Search Engines">
  <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="MIT License">
  <img src="https://img.shields.io/badge/API_keys-zero-red" alt="Zero API Keys">
</p>

---

## 🌐 这是什么？

**全能搜 (OmniSearch)** 是一个**零外部 API 依赖**的通用 AI Agent 搜索技能文件（SKILL.md）。它利用任意 AI Agent 的内置搜索工具，智能构建查询并解析结果，一站式覆盖 **SerpApi（100+ 搜索引擎聚合）** + **Tavily Search（内容提取/爬取/深度研究）** 的全部核心功能。

### 🎯 核心理念

```
不用任何 API Key → 不用注册任何服务 → 不用安装任何依赖
只依赖 Agent 自带的搜索 + 抓取工具 → 智能路由 + 查询构建 → 格式化输出
```

---

## ✨ 功能矩阵

### 🌐 网页搜索（8引擎）
Google · Bing · DuckDuckGo · 百度 · Yahoo · Yandex · Naver · Brave

### 🛒 购物搜索（5引擎）
Amazon 搜索+详情 · eBay · Walmart · Google Shopping · 商品比价

### 💼 职位搜索（4引擎）
Google Jobs · LinkedIn · Indeed · Dice · 含薪资/技术栈/公司信息

### 🎓 学术研究（3引擎）
Google Scholar · arXiv · 专利搜索 · 含摘要/引用/作者

### 📰 新闻搜索 · 🎬 媒体搜索 · 📍 地图本地 · ✈️ 旅行搜索 · 📱 应用搜索

### 📄 内容提取（Tavily Extract 等效）
单URL提取 · 批量提取 · Markdown/纯文本 · 深度控制

### 🕷️ 网站爬取（Tavily Crawl 等效）
递归抓取 · 语义筛选 · 树状报告

### 🗺️ URL发现（Tavily Map 等效）
站点枚举 · 路径发现 · site:操作符

### 🔬 深度研究（Tavily Research 等效）
多源并行搜索 · 来源验证 · 交叉验证 · 结构化报告

---

## 🚀 安装方式

### 方式1：npx skills（推荐，55+ Agent通用）

```bash
# 从 GitHub 安装
npx skills add pengboyjak/omnipotent-search --skill omnipotent-search

# 全局安装（所有项目可用）
npx skills add pengboyjak/omnipotent-search --skill omnipotent-search -g

# 指定特定 Agent
npx skills add pengboyjak/omnipotent-search --skill omnipotent-search -a claude-code
npx skills add pengboyjak/omnipotent-search --skill omnipotent-search -a codex
npx skills add pengboyjak/omnipotent-search --skill omnipotent-search -a cursor
```

### 方式2：手动安装

```bash
# 克隆仓库
git clone https://github.com/pengboyjak/omnipotent-search.git

# 复制到 Agent 技能目录
# Claude Code:
cp SKILL.md ~/.claude/skills/omnipotent-search/SKILL.md

# Codex:
cp SKILL.md ~/.codex/skills/omnipotent-search/SKILL.md

# Cursor:
cp SKILL.md .cursor/skills/omnipotent-search/SKILL.md

# 其他 Agent：复制到对应 skills 目录
```

### 方式3：直接下载

从 [Releases](https://github.com/pengboyjak/omnipotent-search/releases) 下载 `SKILL.md`，放入任意 Agent 的 skills 目录。

---

## 📖 使用示例

### 网页搜索
```
"搜一下量子计算最新进展"
"Google 搜索 React 19 新特性"
"百度搜索人工智能政策"
```

### 购物比价
```
"比价 MacBook Pro 16寸，找最低价"
"搜 Amazon 机械键盘"
"eBay 找二手相机"
```

### 职位搜索
```
"找远程前端工程师岗位，要薪资范围"
"LinkedIn 搜 Go 后端开发"
```

### 学术研究
```
"搜论文：transformer attention mechanism 2026"
"查专利：量子加密"
```

### 内容提取
```
"提取这个网页的完整内容"
"抓取这篇博客转成 Markdown"
```

### 深度研究
```
"深度研究 AI Agent 最新发展趋势"
"综合调研云计算成本优化方案"
```

---

## 🏗️ 支持的所有 Agent

全能搜基于标准 SKILL.md 格式，兼容所有支持 skills.sh 生态的 AI Agent：

| 类别 | Agent |
|------|-------|
| **终端 Agent** | Claude Code · Codex · Gemini CLI · OpenClaw · OpenCode · pi |
| **IDE Agent** | Cursor · Windsurf · Cline · Continue · Aider · Roo Code |
| **平台 Agent** | GitHub Copilot · Antigravity · Amp · Kiro · Qoder |
| **其他** | 任何支持 SKILL.md 格式的 AI Agent |

> 本技能不依赖任何特定 Agent 的专有工具。任何具备 `WebSearch` 和 `WebFetch`（或等效功能）的 Agent 均可完整使用。

---

## 📁 项目结构

```
omnipotent-search/
├── SKILL.md              # 核心技能文件（466行）
├── README.md             # 本文件
├── LICENSE               # MIT 许可证
├── .gitignore            # Git 忽略配置
└── assets/
    └── wechat-donate.jpg # 微信打赏二维码
```

---

## 🔧 技术原理

```
用户自然语言查询
        │
        ▼
┌───────────────────┐
│  智能路由决策树      │  ← 识别搜索类型（购物/职位/学术/新闻...）
└───────────────────┘
        │
        ▼
┌───────────────────┐
│  查询构建引擎       │  ← 追加 site:/OR/""/地域/时效等操作符
└───────────────────┘
        │
        ▼
┌───────────────────┐
│  Agent内置工具      │  ← WebSearch / WebFetch (零外部依赖)
└───────────────────┘
        │
        ▼
┌───────────────────┐
│  结果格式引擎       │  ← 购物表格/职位卡片/学术引文/研究报告
└───────────────────┘
        │
        ▼
    结构化输出
```

---

## ❓ FAQ

**Q: 为什么不需要 API Key？**
A: 技能利用 Agent 自带的内置搜索工具（如 WebSearch/WebFetch），不调用任何外部付费 API。

**Q: 和 SerpApi/Tavily 有什么区别？**
A: SerpApi/Tavily 是商业 API 服务，需要注册付费。全能搜功能完全等效，但零成本、零依赖。

**Q: 支持哪些 Agent？**
A: 支持 55+ 种 AI Agent，包括 Claude Code、Codex、Cursor、Windsurf、Gemini CLI 等。任何支持标准 SKILL.md 的 Agent 均可使用。

**Q: 搜索结果和商业 API 一样好吗？**
A: 搜索结果取决于 Agent 自带搜索工具的质量。全能搜的价值在于智能查询构建、结果解析和格式化，让通用搜索工具实现专用搜索引擎的效果。

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

- 🐛 发现问题 → [提交 Issue](https://github.com/pengboyjak/omnipotent-search/issues)
- ✨ 有新想法 → [提交 PR](https://github.com/pengboyjak/omnipotent-search/pulls)
- 📖 完善文档 → 直接提 PR

---

## 💰 打赏支持

如果这个项目对你有帮助，欢迎请作者喝杯咖啡 ☕

<p align="center">
  <img src="assets/wechat-donate.jpg" width="300" alt="微信打赏">
</p>

<p align="center">
  <b>微信扫码，支持作者 ✨</b><br>
  <sub>每一份支持都是持续维护的动力 ❤️</sub>
</p>

---

## 📄 许可证

[MIT License](LICENSE) — 自由使用、修改、分发。

---

<p align="center">
  <sub>Made with ❤️ for the AI Agent community</sub>
</p>
