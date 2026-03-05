# MEMORY.md - Kilwa Dashboard 项目记忆

> 此文件记录项目的决策、变更和开放问题，供 subagents 快速对齐上下文。

---

## 📅 变更日志

### 2026-03-03
- **项目切换**：从 cs373_final_project 切换到 Kilwa-dashboard
- **服务启动**：Backend (localhost:8000) + Frontend (localhost:3000) 已启动
- **依赖安装**：Python venv + npm 依赖已安装

---

## ✅ 已决策

1. **项目状态**：✅ 已完成（所有 Phase 1-4 完成）
2. **技术栈**：
   - Backend: FastAPI + PostgreSQL + FinBERT + VADER + TextBlob
   - Frontend: Next.js 14 + React + Tailwind CSS + Recharts
3. **核心功能**：
   - Web Scraper 健康监控（字段完整性、数据质量摘要）
   - Sentiment Analysis 引擎对比（FinBERT vs VADER+TextBlob）
   - 手动文章上传测试、翻译准确性分析
4. **数据源**：kilwa_db_dump_20251110_201028.sql

---

## ❓ 开放问题

- [ ] 新功能需求待确认
- [ ] 是否需要优化现有功能
- [ ] 是否需要集成更多资源

---

## 💡 设计思路

### 为什么选择这个技术栈？
- FastAPI：高性能异步 API，自动文档生成
- Next.js 14：React 框架，支持 SSR 和 App Router
- FinBERT：金融领域情感分析，比通用模型更准确
- Recharts：React 图表库，易于集成

### 项目依赖资源
- **kilwa-backend-main**：提供现有 sentiment analyzer 代码
  - `etl/transform/sentiment_analyzer.py` - VADER + TextBlob
  - `etl/transform/finbert_analyzer.py` - FinBERT
- **kilwa-frontend**：可能共享设计风格或组件

---

## 🚨 注意事项

- **运行位置**：必须从项目根目录运行
- **数据库**：PostgreSQL 需要运行（kilwa_dashboard 数据库）
- **端口占用**：Backend: 8000, Frontend: 3000
- **Python 版本**：3.10 或 3.11（3.12+ 不兼容）
- **FinBERT 模型**：首次运行会下载模型

---

## 📊 项目结构

```
Kilwa-dashboard/
├── PROJECT.md              # 项目需求与进度
├── MANUAL.md               # 用户手册（中文）
├── MANUAL_ENG.md           # 用户手册（英文）
├── backend/                # FastAPI 后端
│   ├── main.py            # API 入口
│   ├── database.py        # 数据库连接
│   ├── models.py          # SQLAlchemy 模型
│   ├── requirements.txt   # Python 依赖
│   ├── sentiment_analyzer.py  # VADER + TextBlob
│   ├── finbert_analyzer.py    # FinBERT
│   └── routes/
│       ├── scraper.py     # Scraper 相关 API
│       ├── sentiment.py   # Sentiment 相关 API
│       └── upload.py      # 文件上传 API
└── frontend/              # Next.js 前端
    ├── src/
    │   ├── app/           # App Router
    │   ├── components/    # React 组件
    │   ├── hooks/         # React Hooks
    │   └── lib/           # 工具函数
    └── package.json
```

---

## 🔗 相关项目

- **kilwa-backend-main**：主后端服务（ISI/METI 计算、ETL 管道）
- **kilwa-frontend**：主前端服务（ISI/METI Dashboard）
