# context/todo.md - Kilwa Dashboard 待办清单

> 按 P0/P1/P2 分级，每条必须可执行

---

## 🔴 P0 - 阻塞性任务（必须立即完成）

（待确认新需求）

---

## 🟡 P1 - 本周目标

（待确认新需求）

---

## 🟢 P2 - 后续优化

- [ ] **性能优化**：FinBERT 模型加载优化
- [ ] **UI 优化**：响应式布局改进
- [ ] **功能扩展**：AI 生成的 scraper 性能摘要
- [ ] **测试**：添加单元测试和集成测试

---

## 📋 已完成功能

### Phase 1: 数据分析 & 设计 ✅
- [x] 分析 SQL dump 结构
- [x] 设计数据库 schema
- [x] 确认文章表字段和 sentiment 表结构

### Phase 2: Backend 开发 ✅
- [x] 创建 FastAPI 项目骨架
- [x] 配置 PostgreSQL 数据库连接
- [x] 实现 SQLAlchemy models
- [x] 实现 Scraper metrics API
- [x] 实现 Sentiment analysis API
- [x] 实现文件上传 API
- [x] 集成 VADER / TextBlob
- [x] 集成 FinBERT
- [x] 设置数据库并导入数据
- [x] 测试 API

### Phase 3: Frontend 开发 ✅
- [x] 创建 Next.js 项目
- [x] 实现 Dashboard 布局
- [x] 实现 Scraper 监控页面
  - [x] 字段完整性表格
  - [x] 堆叠条形图
  - [x] 饼图（Health Distribution）
  - [x] 数据质量摘要卡片
- [x] 实现 Sentiment 对比页面
  - [x] Manual Test Tab
  - [x] Upload Test
  - [x] Efficiency Logs Tab
  - [x] Model Accuracy Tab
  - [x] Translation Tab

### Phase 4: 测试 & 部署 ✅
- [x] 端到端 API 测试
- [x] 前端页面测试
- [x] 本地部署验证

---

## 📌 备注

- **优先级定义**：
  - P0：不做就无法继续开发
  - P1：本周必须完成
  - P2：可以推迟到下周或更晚
- **更新频率**：每天结束时更新进度
