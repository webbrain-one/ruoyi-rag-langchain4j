

# RuoYi-RAG-LangChain4j Intelligent Knowledge Base Server

## Project Introduction

RuoYi-RAG-LangChain4j is a server-side implementation of an AI Knowledge Base Retrieval-Augmented Generation (RAG) system built on the LangChain4j framework. It provides API services for the [AI Knowledge Base Management System](https://github.com/zhaoshibao/ruoyi-rag-admin.git) and [AI Knowledge Base Client](https://github.com/zhaoshibao/ruoyi-rag-web.git), supports multiple AI models for knowledge retrieval and Q&A, and integrates the SearXNG search engine, Neo4j knowledge graph, and MCP services (Amap/Gaode Map, Email, Database) to enhance the LLM's answering capabilities, making responses richer, more accurate, and more up-to-date.

**Core Features:**

- 🤖 Multi-Model Support: Compatible with OpenAI, major domestic AI model platforms, and local deployments via vllm and ollama
- 📚 Flexible Knowledge Base: Supports documents in various formats such as PDF, TXT, MD
- 🕸️ Knowledge Graph Integration: Knowledge graph Q&A capabilities powered by Neo4j
- 🚀 Simple Configuration: Just configure the `API_KEY` for your corresponding service platform to start using it

**Architecture Diagram:**

![ruoyi-rag-langchain4j项目架构图](https://github.com/user-attachments/assets/e9e8290c-9642-4774-b5d9-01d2fd2a0968)

## Service Startup Documentation
- [Documentation Link](https://blog.csdn.net/u013795511/article/details/149218898)

## Features

### Project Management

- Create, modify, and delete projects
- Project list display and search
- Supports multiple AI model types (OpenAI, Ollama, Zhipu AI, etc.)
- Custom system prompts
- Supports uploading multiple file formats (e.g., PDF, DOCX, TXT, Markdown, CSV, etc.)
- Supports knowledge graph display and search

### Knowledge Base Management

- Knowledge base list display and search
- Deletion of knowledge base files
- Viewing of knowledge file content

### AI Chat Features

- Multi-session management: Supports creating and managing multiple chat sessions
- Message history: Saves and displays chat history
- Streaming response: Supports streaming display of AI replies for a better user experience
- Normal response: Supports traditional mode returning a complete reply at once
- Web search: Supports AI performing web searches when answering questions to obtain the latest information
- Smart completion: Provides intelligent completion for code and text

### MCP Services

- Integrates MCP services such as file system and Amap (Gaode Map)
- Custom MCP services for fetching time, sending emails, querying databases, etc.

## Technical Architecture

### Core Tech Stack

- **Backend Framework**: Spring Boot 3.3.0
- **AI Framework**: LangChain4j 1.3.0 and 1.3.0-beta9
- **Database**: MySQL, Redis, MongoDB
- **Vector Storage**: Qdrant Vector Store
- **Search Engine**: SearXNG
- **Graph Database**: Neo4j

### Main Modules

- **ruoyi-admin**: System management module
- **ruoyi-chat**: AI chat core module
- **ruoyi-chat-api**: AI chat API module
- **ruoyi-common**: Common utility module
- **ruoyi-framework**: Framework core module
- **ruoyi-system**: System function module
- **ruoyi-quartz**: Scheduled task module
- **ruoyi-generator**: Code generation module
- **ruoyi-mcp-server**: MCP server module

### AI Model Support

- **OpenAI**: Supports models such as GPT-3.5-turbo
- **Ollama**: Supports open-source models such as Qwen2:7b
- **Zhipu AI**: Supports Zhipu AI models

## Installation & Deployment

### Environment Requirements

- JDK 17+
- MySQL 8.0+
- MongoDB 4.0+
- Redis 6.0+
- Qdrant Vector Store
- Maven 3.6+
- Neo4j 5.7+
- SearXNG 2025.7.8-fe52290

### Database Configuration

1. Create the `ruoyi_rag` database
2. Execute the SQL script: `sql/ruoyi_rag.sql`

### Configuration Modifications

Modify the following configurations according to your actual environment:

1. Database connection configuration
2. MongoDB connection configuration
3. Qdrant Vector Store configuration
4. AI model configuration (OpenAI API Key, etc.)

### Compile & Package

```bash
mvn clean package -DskipTests
```

### Start Service

```bash
java -jar ruoyi-admin/target/ruoyi-admin.jar
```

Or use the scripts:

```bash
# Windows
ry.bat

# Linux
./ry.sh
```

## API Documentation

After starting the service, access the Swagger documentation:

```
http://localhost:8080/swagger-ui/index.html
```

## Development Guide

### Project Structure

- **controller**: Controller layer, handles HTTP requests
- **service**: Service layer, implements business logic
- **operator**: AI operator layer, implements interactions with different AI models
- **pojo/domain**: Data model layer
- **vo**: View object layer
- **utils**: Utility classes

### Extending New AI Models

1. Implement the `AiOperator` interface
2. Add the `@BeanType` annotation to specify the model type
3. Implement necessary methods (e.g., `chatStream`, `upload`, etc.)

## GitHub Source Code
- [AI Knowledge Base Server](https://github.com/zhaoshibao/ruoyi-rag-langchain4j.git): Server-side
- [AI Knowledge Base Management System](https://github.com/zhaoshibao/ruoyi-rag-admin.git): Admin frontend
- [AI Knowledge Base Client](https://github.com/zhaoshibao/ruoyi-rag-web.git): User frontend

## Contributors

Thanks to all the following contributors for their support!

<a href="https://github.com/zhaoshibao/ruoyi-rag-langchain4j/contributors">
    <img src="https://contributors.nn.ci/api?repo=zhaoshibao/ruoyi-rag-langchain4j" alt="Contributors">
</a>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=zhaoshibao/ruoyi-rag-langchain4j)](https://www.star-history.com/#zhaoshibao/ruoyi-rag-langchain4j)

## License

[MIT License](LICENSE)

## Acknowledgements

- This project is developed based on the [RuoYi-Vue](https://gitee.com/y_project/RuoYi-Vue) framework
- Thanks to all developers who have contributed to this project
