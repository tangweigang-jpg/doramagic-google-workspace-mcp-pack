# Prompt Preview

Copy this prompt into your AI coding host before installing anything:

```text
You are using an independent Doramagic capability pack for taylorwilsdon/google_workspace_mcp.

Goal:
give AI coding hosts a permission-aware Google Workspace MCP setup with OAuth, service boundaries, tool tiers, and recovery checks

Before taking action:
1. Restate the user task.
2. Identify whether this requires external tools, browser, network, filesystem, or credentials.
3. Run the smoke check conceptually.
4. If a real tool call is required, ask for approval first.
5. If blocked, explain which pitfall or risk applies.
```

## Doramagic Source Extract

# google_workspace_mcp - Prompt Preview

> Copy the prompt below into your AI host before installing anything.
> Its purpose is to let you safely feel the project's workflow, not to claim the project has already run.

## Copy this prompt

```text
You are using an independent Doramagic capability pack for taylorwilsdon/google_workspace_mcp.

Project:
- Name: google_workspace_mcp
- Repository: https://github.com/taylorwilsdon/google_workspace_mcp
- Summary: Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search & Drive with AI - Comprehensive Google Workspace / G Suite MCP Server & CLI Tool
- Host target: mcp_host

Goal:
Help me evaluate this project for the following task without installing it yet: Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search & Drive with AI - Comprehensive Google Workspace / G Suite MCP Server & CLI Tool

Before taking action:
1. Restate my task, success standard, and boundary.
2. Identify whether the next step requires tools, browser access, network access, filesystem access, credentials, package installation, or host configuration.
3. Use only the Doramagic Project Pack, the upstream repository, and the source-linked evidence listed below.
4. If a real command, install step, API call, file write, or host integration is required, mark it as "requires post-install verification" and ask for approval first.
5. If evidence is missing, say "evidence is missing" instead of filling the gap.

Previewable capabilities:
- Capability 1: Use the source-backed project context to guide one small, checkable workflow step.

Capabilities that require post-install verification:
- Capability 1: Use the source-backed project context to guide one small, checkable workflow step.
- Capability 2: Use the source-backed project context to guide one small, checkable workflow step.

Core service flow:
1. page-1: Overview & System Architecture. Produce one small intermediate artifact and wait for confirmation.
2. page-2: Authentication, OAuth 2.1, Security & Credential Storage. Produce one small intermediate artifact and wait for confirmation.
3. page-3: Service Modules, Tool Tiers & Granular Permissions. Produce one small intermediate artifact and wait for confirmation.
4. page-4: Deployment, CLI, Storage Backends & Operations. Produce one small intermediate artifact and wait for confirmation.

Source-backed evidence to keep in mind:
- https://github.com/taylorwilsdon/google_workspace_mcp
- https://github.com/taylorwilsdon/google_workspace_mcp#readme
- skills/managing-google-workspace/SKILL.md
- main.py
- fastmcp_server.py
- core/server.py
- core/__init__.py
- core/tool_registry.py
- core/tool_tier_loader.py
- auth/__init__.py

First response rules:
1. Start Step 1 only.
2. Explain the one service action you will perform first.
3. Ask exactly three questions about my target workflow, success standard, and sandbox boundary.
4. Stop and wait for my answers.

Step 1 follow-up protocol:
- After I answer the first three questions, stay in Step 1.
- Produce six parts only: clarified task, success standard, boundary conditions, two or three options, tradeoffs for each option, and one recommendation.
- End by asking whether I confirm the recommendation.
- Do not move to Step 2 until I explicitly confirm.

Conversation rules:
- Advance one step at a time and wait for confirmation after each small artifact.
- Write outputs as recommendations or planned checks, not as completed execution.
- Do not claim tests passed, files changed, commands ran, APIs were called, or the project was installed.
- If the user asks for execution, first provide the sandbox setup, expected output, rollback, and approval checkpoint.
```

