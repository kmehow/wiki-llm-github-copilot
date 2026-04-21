# wiki-llm-github-copilot

Skill-based wiki-llm implementation of [Andrej Karpathy's wiki concept](https://github.com/karpathy/llm.c) — build an AI-powered knowledge base from your sources using Obsidian and VS Code.

## Table of Contents
- [What is this?](#what-is-this)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Building Your Knowledge Base](#building-your-knowledge-base)
- [Maintaining Your Wiki](#maintaining-your-wiki)
- [Searching Your Wiki](#searching-your-wiki)
- [Disclaimer](#disclaimer)

## What is this?

This project combines the LLM wiki pattern with VS Code's Copilot Chat to help you build a connected knowledge base. You maintain raw sources (files, code, documents) in a designated `_raw/` folder, and AI skills automatically distill them into an interconnected wiki of markdown pages in Obsidian. Perfect for capturing project knowledge, researching topics, or maintaining a personal knowledge network.

## Prerequisites

1. **Obsidian** — latest version recommended
2. **This repository** — clone to your local disk
3. **VS Code with Copilot Chat** — enabled and configured
4. **Skills setup** — add the `skills` directory to your VS Code Chat settings under `Agent Skills Locations`, or copy all skills to `~/.copilot/skills`
   - You can also create a symlink: `ln -s /path/to/repo/skills ~/.copilot/skills`

## Getting Started

1. **Create a vault in Obsidian** — Open or create a new vault (a directory to hold your wiki). Obsidian will automatically create a `.obsidian` directory with necessary configuration.

2. **Configure environment** — In your vault directory:
   - Copy `.env-example` to `.env` (from this repository)
   - Update `OBSIDIAN_VAULT_PATH` to the absolute path of your vault directory
   
   Example:
   ```
   OBSIDIAN_VAULT_PATH=/path/to/your/vault
   ```

3. **Open vault in VS Code** — Open your vault directory in VS Code

4. **Initialize the wiki** — In VS Code Chat, run:
   ```
   wiki-setup
   ```
   This skill initializes your wiki structure with required directories and configuration files.

## Building Your Knowledge Base

You have several options for adding sources to your wiki:

### From Markdown files
1. Paste markdown files into the `_raw/` directory in your vault
2. In VS Code Chat, run:
   ```
   wiki ingest
   ```
   You can provide context about the files (e.g., "I've added documentation about user authentication") for better understanding.

### From code repositories
1. Copy your `.env` file to another repository directory
2. Open that repository in VS Code
3. In VS Code Chat, run:
   ```
   update my wiki with the knowledge gathered from this repository
   ```
4. For targeted updates, use:
   ```
   update my wiki with missing knowledge about [topic]
   ```

### From raw data or exports
For chat logs, meeting transcripts, CSV data, or other dumps:
- Copy content to `_raw/`
- Run: `wiki ingest` (the system will auto-detect the format)

## Maintaining Your Wiki

**Health checks** — After each update, run in VS Code Chat:
```
wiki-lint
```
This verifies your wiki for:
- Broken wikilinks
- Orphaned pages
- Missing references
- Inconsistent tags

You'll receive suggestions to fix any issues found.

## Searching Your Wiki

Your vault is also open in **Obsidian** — use it to visualize your growing knowledge graph and browse pages directly.

For semantic searches across your wiki, use VS Code Chat:
```
check my wiki about the connection between [topic A] and [topic B]
```
or
```
explain the concept of [topic] using my wiki
```

This searches across your entire knowledge base and synthesizes answers with citations.

## Disclaimer

This is an actively developed concept. Key things to know:

- **Variation is normal** — Building the same wiki twice from identical sources may produce slightly different results due to the non-deterministic nature of LLM processing. Both are valid.
- **Consistency matters** — Run `wiki-lint` regularly to maintain quality and catch issues early.
- **Start small** — Begin with one or two sources to understand the workflow, then scale up.
- **Customize tags** — Establish a tag taxonomy that makes sense for your domain (see `wiki-tag-taxonomy` skill).