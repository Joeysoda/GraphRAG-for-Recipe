# 基于 GraphRAG 的智能菜谱系统

## 项目简介
本项目是一个集成了 Neo4j 知识图谱与 Milvus 向量库的 GraphRAG 系统。针对传统 RAG 无法处理复杂多跳推理的痛点，实现了从向量检索到图检索的架构升级。系统使用开源菜谱数据，构建了一套包含智能路由、子图推理、多级降级在内的模块化 RAG 解决方案。

## 核心功能

### 1. 双引擎混合检索 (Dual-Engine Retrieval)
- **Milvus 向量检索**: 采用基于百分位阈值的语义分块结合 Markdown 标题层级的结构化分块，保障语义完整性。
- **Neo4j 图检索**: 构建领域本体，支持最大 3 跳的多跳图遍历与知识子图提取，捕捉食材替代、菜系演化等隐含关联。

### 2. 智能查询路由 (Intelligent Query Router)
实现 LLM 驱动的四维查询分析框架，对 Query 进行量化评分（0-1）：
- **简单查询 (Score < 0.4)**: 路由至传统 Milvus 向量检索。
- **复杂推理 (Score > 0.7)**: 路由至 Neo4j 知识图谱推理。
- **中等查询**: 启用混合查找机制。

### 3. 检索优化与重排
- **混合检索**: BGE-small 语义检索 + BM25 关键词检索双路并行。
- **RRF 重排**: 引入倒数排名融合算法 (Reciprocal Rank Fusion) 对齐结果。
- **上下文回溯**: 配合 Sentence Window 技术，通过 parent_id 自动回溯上下文，消除信息碎片化。

## 快速开始

### 环境要求
- Python 3.10+
- Docker & Docker Compose (用于启动 Neo4j 和 Milvus)

### 启动基础设施
在项目根目录（`all-in-rag-main/code` 目录）下运行 Docker Compose：
```bash
# 启动 Neo4j 和 Milvus
docker-compose up -d
```
*注意：请确保 docker-compose.yml 文件位于上级目录或正确配置路径。*

### 安装依赖
```bash
pip install -r requirements.txt
```

### 配置环境变量
复制 `.env.example` 为 `.env` 并配置：
```ini
# Neo4j 配置
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password

# Milvus 配置
MILVUS_HOST=localhost
MILVUS_PORT=19530

# LLM 配置
LLM_API_KEY=your_api_key
```

### 运行系统
```bash
# 运行主程序进行交互式问答
python main.py
```

## 项目结构
```
C9/
├── rag_modules/            # 核心 RAG 模块
│   ├── graph_rag_retrieval.py   # 图检索实现
│   ├── hybrid_retrieval.py      # 混合检索实现
│   ├── intelligent_query_router.py # 查询路由
│   └── ...
├── agent/                  # 数据处理 Agent (Markdown -> Json -> Cypher)
├── config.py               # 系统配置
├── main.py                 # 主程序入口
└── requirements.txt        # 依赖列表
```

## 性能评估
使用开源 Benchmark RecipeQA 进行评估，在 Recall, Precision, Top-K 性能上均比传统 RAG 提升 20% 以上。
