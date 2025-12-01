# DMind

跨平台 AI 助理：知识库 + 私人结构化数据库 + AI Chat（KMP + Supabase + Kuikly）

> **DMind** 是一个基于 **Kotlin Multiplatform（KMP）** 的跨平台 AI 助理框架，实现“个人大脑”能力：
> **AI Chat + 知识库 + 私人结构化数据库 + 多平台原生能力扩展**。
> 技术栈包括 Supabase、OpenAI/Anthropic、Kuikly、SQLDelight，并针对 iOS / Android / 鸿蒙分别集成原生特性。

---

# ✨ 特性亮点

### 💬 AI Chat（跨平台共享）

- 多模型支持（OpenAI / Anthropic / Gemini）
- 上下文管理、消息摘要、历史裁剪
- 插件式知识注入（Knowledge RAG + Structured Query）
- 支持自定义系统 Prompt & Chat Preset

### 📚 知识库（Knowledge Base）

- 文本/笔记/网页内容向量化存储（Supabase pgvector）
- 语义检索 + 上下文生成（RAG）
- 标签化、分类、分组管理
- 多设备实时同步（Supabase Realtime）

### 📊 私人结构化数据库（Personal DB）

- 自定义 Schema（类似 Notion 数据库）
- 适用于记账、运动记录、健康跟踪等场景
- 自然语言 → SQL / Supabase Query
- 可被 AI Chat 查询并生成分析报告

### 🚀 多平台原生增强能力

#### 🍎 iOS

- **AppIntents + Siri Shortcuts**（语音快捷指令）
- **WidgetKit**（知识摘要 / 支出统计 / Chat 快捷入口）
- **Spotlight Search**（笔记索引与快速打开）
- **通知中心扩展**（AI 日报/周报）

#### 🤖 Android

- **App Widgets**（桌面卡片）
- **系统快捷操作（Quick Actions）**
- **WorkManager 后台任务**（定期同步、自动生成报告）
- **Assistant Deep Integration**（语音触发 AI 操作）

#### 🌏 鸿蒙（HarmonyOS）

- **服务卡片（Service Cards）**：知识摘要、统计面板
- **AbilityKit**：语音 Assistant 触发 AI 操作
- **跨端能力（手机/平板/智慧屏）能力扩展**
- **系统数据接入**（健康数据、文件阅读）

### 🧱 架构清晰、可扩展

- 核心逻辑完全共享（KMP）
- 使用 Kuikly UI 框架构建跨平台界面
- 通过 expect/actual 实现平台能力隔离
- 可插拔的 AI Provider / Storage Provider

---

# 🏗️ 项目架构

```
/app
 ├── shared/                      # KMP 核心逻辑
 │    ├── ai/                     # AI Chat, RAG, Prompt, Context
 │    ├── knowledge/              # 知识库管理、向量检索
 │    ├── personaldb/             # 自定义结构化数据模块
 │    ├── data/                   # Supabase/Repo 层
 │    ├── db/                     # SQLDelight 本地缓存
 │    ├── platform/               # 平台扩展接口 expect/actual
 │    └── utils/
 │
 ├── integrations/
 │    ├── supabase/               # Supabase 客户端封装
 │    ├── openai/                 # AI Provider 封装
 │    └── system/                 # 统一系统能力（通知等）
 │
 ├── iosApp/                      # iOS 特性：Siri、Widget、Spotlight
 ├── androidApp/                  # Android 特性：Widget、WorkManager
 └── harmonyApp/                  # 鸿蒙系统能力：卡片、AbilityKit
```

---

# 🔌 技术栈

### **前端 / 客户端**

- **Kotlin Multiplatform (KMP)**
- **Kuikly**（腾讯跨平台 UI 框架）
- **Compose Multiplatform**
- SQLDelight（本地数据库）
- Kotlin Coroutines & Flow

### **后端**

- **Supabase**

  - PostgreSQL
  - Auth
  - Edge Functions
  - Realtime
  - pgvector（向量存储）

### **AI**

- OpenAI
- Anthropic
- Gemini
- 可扩展本地模型（通过 custom provider）

---

# 📦 功能模块详情

## 1. AI Chat 模块

- 上下文维护与消息裁剪
- 带检索增强的系统 Prompt
- 解析用户意图 → 决定是否调用知识库/数据库
- 支持插件化扩展（如“查询记账”“生成日报”）

## 2. 知识库模块

- 支持用户输入文本、复制内容、网页内容
- 自动向量化（embedding）
- 自动摘要
- 语义检索
- 提供给 Chat 模块参考

## 3. 私人结构化数据库

- 用户可自定义表结构（如 Notion Database）
- Supabase JSONB / Table Schema
- SQL 层自动生成
- AI 可通过自然语言查询

---

