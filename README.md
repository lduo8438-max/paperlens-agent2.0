# PaperLens-Agent

[English](#english) | [简体中文](#简体中文)

---

## English

### Structure-Aware Academic Paper Analysis System

A RAG system that understands paper section structure for intelligent document analysis.

#### Features

- PDF structure detection (abstract, introduction, methods, etc.)
- Structure-aware intelligent chunking (not simple token splitting)
- Query routing agent (summary / section / Q&A)
- Answers with source citations (section + page number)
- Multi-document support and management
- Interactive Streamlit UI

#### Tech Stack

`streamlit` · `pymupdf` · `sentence-transformers` · `chromadb` · `openai` · `langchain` · `pydantic-settings`

#### Installation

```bash
pip install -r requirements.txt
cp .env.example .env
# Fill in your OPENAI_API_KEY in .env
```

#### Configuration

Edit `config/config.yaml` to adjust parameters:
- OpenAI model and parameters
- RAG chunk size and overlap
- Vector store path
- UI settings

#### Run

```bash
streamlit run ui/app.py
```

#### Project Structure

```
parser/     # PDF structure detection + chunking
rag/        # Embedding, vector store, RAG pipeline
agent/      # Query routing
ui/         # Streamlit application
models/     # Pydantic data models
config/     # Configuration management
tests/      # Test scripts
data/       # Sample PDFs and vector database
docs/       # Design documents and implementation plans
```

#### Recent Updates

- ✅ Configuration management system (YAML + pydantic-settings)
- ✅ Enhanced error handling with Chinese error messages
- ✅ Optimized chunking strategy (LangChain + overlap)
- ✅ Multi-document support and management UI
- ✅ Improved prompt quality and citation formatting
- ✅ Full Chinese localization

---

## 简体中文

### 结构感知的学术论文分析系统

理解论文章节结构的 RAG 系统，用于智能文档分析。

#### 功能特点

- PDF 结构检测（摘要、引言、方法等）
- 结构感知的智能分块（非简单 token 切割）
- 查询路由代理（摘要 / 章节 / 问答）
- 带来源标注的回答（章节 + 页码）
- 多文档支持和管理
- 交互式 Streamlit UI

#### 技术栈

`streamlit` · `pymupdf` · `sentence-transformers` · `chromadb` · `openai` · `langchain` · `pydantic-settings`

#### 安装

```bash
pip install -r requirements.txt
cp .env.example .env
# 在 .env 中填入你的 OPENAI_API_KEY
```

#### 配置

编辑 `config/config.yaml` 调整参数：
- OpenAI 模型和参数
- RAG chunk 大小和 overlap
- 向量存储路径
- UI 设置

#### 运行

```bash
streamlit run ui/app.py
```

#### 项目结构

```
parser/     # PDF 结构检测 + 分块
rag/        # Embedding, 向量存储, RAG pipeline
agent/      # 查询路由
ui/         # Streamlit 应用
models/     # Pydantic 数据模型
config/     # 配置管理
tests/      # 测试脚本
data/       # 示例 PDF 和向量数据库
docs/       # 设计文档和实施计划
```

#### 最近更新

- ✅ 配置管理系统（YAML + pydantic-settings）
- ✅ 增强错误处理和中文错误提示
- ✅ 优化分块策略（LangChain + overlap）
- ✅ 多文档支持和管理界面
- ✅ 改进 Prompt 质量和引用标注
- ✅ 全面中文化

---

## License

MIT
