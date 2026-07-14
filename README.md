# MCP Chat

> **About this project:** This is my implementation from [Anthropic's free "Introduction to Model Context Protocol" course](https://anthropic.skilljar.com/introduction-to-model-context-protocol) (Anthropic Academy). Starting from a skeleton chat app.
>
> - **MCP server** (`mcp_server.py`) — exposes a document store to the model through MCP **tools** (`read_doc_contents`, `edit_document`), **resources** (`docs://documents` listing and per-document fetch), and a **prompt** (`format`, which rewrites a document in Markdown)
> - **MCP client** (`mcp_client.py`) — an async client that spawns the server over stdio, manages the session lifecycle, and wraps tool calls, resource reads, and prompt retrieval
> - Integration of both into a Claude-powered CLI chat loop, with `@document` mentions backed by MCP resources and `/commands` backed by MCP prompts

MCP Chat is a command-line interface application that enables interactive chat capabilities with AI models through the Anthropic API. The application supports document retrieval, command-based prompts, and extensible tool integrations via the MCP (Model Context Protocol) architecture.

## Prerequisites

- Python 3.9+
- Anthropic API Key

## Setup

### Step 1: Configure the environment variables

1. Create or edit the `.env` file in the project root and verify that the following variables are set correctly:

```
ANTHROPIC_API_KEY=""  # Enter your Anthropic API secret key
```

### Step 2: Install dependencies

#### Option 1: Setup with uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. Install uv, if not already installed:

```bash
pip install uv
```

2. Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
uv pip install -e .
```

4. Run the project

```bash
uv run main.py
```

#### Option 2: Setup without uv

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install anthropic python-dotenv prompt-toolkit "mcp[cli]==1.8.0"
```

3. Run the project

```bash
python main.py
```

## Usage

### Basic Interaction

Simply type your message and press Enter to chat with the model.

### Document Retrieval

Use the @ symbol followed by a document ID to include document content in your query:

```
> Tell me about @deposition.md
```

### Commands

Use the / prefix to execute commands defined as prompts in the MCP server:

```
> /format deposition.md
```

Commands will auto-complete when you press Tab.

## Development

To add new documents, edit the `docs` dictionary in `mcp_server.py`.
