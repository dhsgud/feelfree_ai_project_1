# FeelFree AI Project 1

> **Multi-Agent Research & Analysis System**  
> *Forked from [LangAlpha](https://github.com/Chen-zexi/LangAlpha)*

## Overview

FeelFree AI Project 1은 LangChain/LangGraph 기반의 멀티 에이전트 AI 분석 시스템입니다. 원래 금융 분석용으로 개발된 LangAlpha를 기반으로, **다양한 도메인에 적용 가능**하도록 커스터마이징되었습니다.

## Key Features

- 🤖 **Multi-Agent System**: LangGraph 기반 협업 에이전트 워크플로우
- 📊 **Extensible Analysis**: 금융 분석 외 다양한 도메인 적용 가능
- 🔍 **Research Automation**: 자동화된 데이터 수집 및 분석
- 🌐 **Web Interface**: FastAPI 기반 웹 UI

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Language | Python 3.11+ |
| AI/LLM | LangChain, LangGraph |
| Web Framework | FastAPI |
| Database | MongoDB, PostgreSQL |
| Container | Docker, Docker Compose |
| Environment | uv |

## Project Structure

```
feelfree_ai_project_1/
├── src/
│   ├── agent/                    # Agent implementations
│   │   └── market_intelligence_agent/  # Core multi-agent system
│   ├── database/                 # Database models & utilities
│   ├── web/                      # FastAPI web application
│   └── utility/                  # Data retrieval tools
├── models/                       # Valuation models
├── notebooks/                    # Jupyter notebooks
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

## Getting Started

### 1. Prerequisites

- Docker & Docker Compose
- Python 3.11+
- uv (Python package manager)

### 2. Environment Setup

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your API keys
```

### 3. Run with Docker

```bash
# Build and start services
docker-compose up --build -d

# Access web UI at http://localhost:80
```

### 4. Manual Setup (without Docker)

```bash
# Install dependencies with uv
uv sync

# Run the application
python main.py
```

## Configuration

Required API keys in `.env`:

| Key | Description |
|-----|-------------|
| `OPENAI_API_KEY` | OpenAI API key |
| `LANGSMITH_API_KEY` | LangSmith API key |
| `POLYGON_API_KEY` | Polygon.io API key |
| `TAVILY_API_KEY` | Tavily Search API key |
| `ALPHA_VANTAGE_API_KEY` | Alpha Vantage API key |

## Customization Guide

이 프로젝트를 다른 도메인에 적용하려면:

1. **Agents 커스터마이징**: `src/agent/market_intelligence_agent/agents/` 수정
2. **Tools 확장**: `src/agent/market_intelligence_agent/tools/` 에 새 도구 추가
3. **Prompts 수정**: `src/agent/market_intelligence_agent/prompts/` 조정

## Original Project

This project is forked from [LangAlpha](https://github.com/Chen-zexi/LangAlpha) by Alan Chen.

---

*FeelFree AI Project 1 - Making AI research accessible and extensible*