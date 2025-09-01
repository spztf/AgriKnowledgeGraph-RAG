# AgriKnowledgeGraph-RAG

一个综合的农业知识图谱检索增强生成系统，集成了DeepKE、AmpliGraph和GraphRAG概念。

## 项目概述

本项目旨在构建一个完整的农业知识图谱RAG系统，包含：
- 使用DeepKE进行农业实体关系抽取
- 使用AmpliGraph进行知识图谱推理和补全
- 使用GraphRAG概念处理复杂农业查询

## 功能特性

- 📚 农业文档知识抽取
- 🧠 知识图谱构建与推理
- 🔍 智能检索与问答
- 📊 农业趋势分析

## 技术栈

- Python 3.8+
- DeepKE (知识抽取)
- AmpliGraph (图谱推理)
- LangChain (RAG框架)
- Neo4j/NetworkX (图谱存储)
- FastAPI (Web服务)

## 安装

```bash
git clone https://github.com/spztf/AgriKnowledgeGraph-RAG.git
cd AgriKnowledgeGraph-RAG
pip install -r requirements.txt
```

## 项目结构

```
AgriKnowledgeGraph-RAG/
├── data/                 # 农业数据集
├── src/                  # 源代码
├── models/               # 训练好的模型
├── config/               # 配置文件
├── docs/                 # 文档
├── tests/                # 测试文件
└── examples/             # 使用示例
```

## 快速开始

1. 准备农业文档数据
2. 运行知识抽取流程
3. 构建知识图谱
4. 启动RAG服务

## 贡献

欢迎提交Issue和Pull Request！

## 许可证

MIT License