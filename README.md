# ai-qa-roadmap

软件工程专业 → AI 测试工程师 / 测试开发的学习路线与作品仓库。

## 目标

- 掌握软件测试基础：测试理论、用例设计、缺陷管理、接口测试、SQL、Linux
- 掌握自动化测试：pytest + requests + Allure + Playwright
- 掌握 AI 测试：LLM / Prompt / RAG 评测、LLM-as-a-Judge、AI 安全测试
- 产出 2 个真实可运行的 GitHub 项目：
  1. 接口自动化测试框架（pytest + requests + YAML + Allure + CI）
  2. RAG 问答评测（评测集 + 指标 + BadCase + 优化对比）

## 学习计划

37 个学习日，2026.12.25 – 2027.02.05；每天 14:00–17:00、19:00–22:00，每周 6 天，周日休息。

- 阶段 0：认知、环境与用例设计
- 阶段 1：测试基础与接口入门
- 阶段 2：接口自动化与项目 1
- 阶段 3：UI 自动化与 AI 入门
- 阶段 4：AI 测试专项
- 阶段 5：RAG 评测项目与高频题复习
- 阶段 6：简历、模拟面试与投递冲刺

## 学习文档

- [测试概念背诵手册（Markdown）](docs/测试概念背诵手册.md)：测试基础、用例设计、缺陷、接口、SQL、Linux、Python、自动化、AI 测试、项目面试、高频 50 题
- [测试概念背诵手册（网页版）](docs/测试概念背诵手册.html)：浏览器打开，支持打印

## 当前进度

- 状态：进行中（Day 2 / 37）
- 环境：Python 3.11.9、Git、VS Code、Postman、MySQL（逐步补齐）

## 目录规划

```text
ai-qa-roadmap/
├─ README.md
├─ docs/                 # 笔记、测试计划、用例、Bug 报告
├─ projects/
│  ├─ api-test-framework/    # 项目 1：接口自动化框架
│  └─ rag-eval/              # 项目 2：RAG 问答评测
├─ prompts/              # Prompt 模板与校验清单
└─ interview/            # 高频题、错题本、模拟面试记录
```

> 目录会随着学习进度逐步创建和补充，所有内容均为本人学习过程中的真实产出。

## 更新记录

- 2026-12-26：初始化学习仓库，配置 Python 3.11.9 虚拟环境。
