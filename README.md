# date-tool-mcp

一个基于 [FastMCP](https://github.com/modelcontextprotocol/python-sdk) 的日期工具 MCP 服务器，可直接部署到 ChatMCP（kaneai）平台，或本地通过 stdio / SSE / Streamable HTTP 传输接入任意 MCP 客户端。

## ✨ 功能特性

- 🗓️ **`get_today`** — 返回当天日期（YYYY-MM-DD 格式）
- 🚀 零配置启动，支持 stdio（默认）、SSE、Streamable HTTP 三种传输模式
- 📦 符合 ChatMCP 发布规范，附带 `chatmcp.yaml` 元数据
- 🧩 可一键接入 Claude Desktop、Trae、LangChain 等 MCP 生态

## 📁 目录结构

```
mcp发布/
├── server.py           # MCP 服务器入口（FastMCP 实现）
├── requirements.txt    # Python 依赖
├── chatmcp.yaml        # ChatMCP 平台发布元数据
└── README.md           # 本文件
```

## 🛠️ 技术栈

| 组件 | 版本 | 说明 |
|------|------|------|
| Python | ≥ 3.10 | 运行环境 |
| mcp | ≥ 1.28.1 | FastMCP 框架（Model Context Protocol Python SDK） |

## 🚀 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 本地运行（stdio 模式）

```bash
python server.py
```

stdio 是 MCP 的默认传输，服务器会通过 stdin/stdout 与客户端以 JSON-RPC 协议通信。单独运行时不会有任何输出，这是正常的——它等待客户端发起连接。

### 3. 以 HTTP 方式运行（SSE / Streamable HTTP）

需要在代码中显式指定 transport：

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http", host="0.0.0.0", port=8000)
```

## 📥 接入 MCP 客户端

### Claude Desktop

编辑 `~/.claude/claude_desktop_config.json`（Windows 路径：`%APPDATA%\Claude\claude_desktop_config.json`）：

```json
{
  "mcpServers": {
    "date-tool-mcp": {
      "command": "python",
      "args": ["server.py"]
    }
  }
}
```

### Trae

在 Trae 设置 → MCP Servers 中添加，或在项目 `.trae/mcp.json` 中配置：

```json
{
  "mcpServers": {
    "date-tool-mcp": {
      "command": "python",
      "args": ["server.py"]
    }
  }
}
```

### LangChain（参考父目录 main.py）

```python
from langchain_mcp_adapters.client import MultiServerMCPClient
import asyncio

client = MultiServerMCPClient({
    "date-tool-mcp": {
        "transport": "stdio",
        "command": "python",
        "args": ["server.py"],
    }
})

tools = asyncio.run(client.get_tools())
print([t.name for t in tools])  # ['get_today']
```

## 📦 发布到 ChatMCP（kaneai）

本项目已附带符合 ChatMCP 规范的 `chatmcp.yaml` 元数据文件：

```yaml
name: date-tool-mcp
description: date
author: https://github.com/hty0115/mcp-test
license: MIT
tags:
  - date-tool
  - kaneai
```

1. 将本目录推送到你的 GitHub 仓库
2. 访问 [ChatMCP 平台](https://chatmcp.com)，按指引提交仓库链接
3. 审核通过后即可在 ChatMCP 市场分发

## 🧑‍💻 开发指南

### 添加新工具

在 `server.py` 中继续使用 `@mcp.tool()` 装饰器即可：

```python
from datetime import datetime, timedelta

@mcp.tool()
def get_tomorrow() -> str:
    """返回明天的日期，格式 YYYY-MM-DD。"""
    return (datetime.now() + timedelta(days=1)).strftime("%Y-%m-%d")

@mcp.tool()
def get_days_between(date_a: str, date_b: str) -> int:
    """计算两个日期之间相隔的天数。格式 YYYY-MM-DD。"""
    d1 = datetime.strptime(date_a, "%Y-%m-%d")
    d2 = datetime.strptime(date_b, "%Y-%m-%d")
    return abs((d2 - d1).days)
```

FastMCP 会自动解析函数签名和 docstring，生成 MCP 的 tool schema，无需额外配置。

### 工具编写要点

- **docstring 是必须的** —— 它会作为工具描述暴露给 LLM，影响调用准确率
- **类型注解** —— FastMCP 基于类型注解生成 JSON Schema，务必标注清楚（`str` / `int` / `list[str]` 等）
- **纯函数优先** —— MCP 工具应避免修改全局状态，保证幂等

## 📜 License

MIT © [hty0115](https://github.com/hty0115/mcp-test)
