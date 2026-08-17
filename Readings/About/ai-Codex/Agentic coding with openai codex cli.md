build intelligent agent workflows using Agentic Engineering, MCP, hook, and delivery automation

Daniel Vaughan
2026


# Chapter 2: Getting Started

## Learning Objectives

## What a First Session looks like

## The Bigger picture: Four Surfaces, One Agent

## Prerequisites

## Installation
### npm
```
npm install -g @openai/codex
codex --version
```

Codex CLI provides a built-in update command:
```
codex update # self-update via the package manager used to install
```

The update subcommand detects your installation method (npm, Homebrew or binary) and triggers the appropriate update mechanism. To upgrade manually:
```
npm install -g @openai/codex@latest # npm manual upgrade
```

### homebrew

### direct binary download

### verify the installation

```
codex --version
codex --help
```

### Shell completions


## Authentication

3 paths
### Path 1: ChatGPT subscription (device-code flow)
```
codex login
```

The CLI prints a short code and opens a URL. Log in, enter the code, and Codex stores a credential token in ~/.codex/auth.json (owner read/write only).

### Path 2: API key
```
export OPENAI_API_KEY="sk-..."
```
Add this to your shell profile to make it persist. With an API key you are billed per token; start with a low usage cap while you learn typical session costs.

### Path 3: Enterprise configuration
Edit ~/.codex/config.toml directly:
```
api_base_url = https://your-org.openai.azure.com/...
api_key_source = "azure_ad"
```

## Your First Session

```
git clone https://github.com/danielvaughan/codex-quickstart-example
cd codex-quickstart-example
codex
```

Type the task
	Find the bug in main.js and fix it. Run the tests before and after to confirm the fix.
	