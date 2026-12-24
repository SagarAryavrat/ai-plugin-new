# TitaPro MCP Plugin

The **TitaPro** plugin connects ChatGPT and compatible AI agents to TitaPro Project Management through the Model Context Protocol (MCP). It provides structured access to core project management workflows—including workspace creation, project tracking, list organization, workflow status configuration, and task management—so teams can plan work, track progress, and stay aligned directly from chat.

## Features

- **Workspaces:** Create and manage workspaces with names and descriptions.
- **Projects:** Organize projects inside existing workspaces.
- **Lists:** Create lists within projects to group related work.
- **Workflows:** Configure custom workflow statuses in order (for example: `Open`, `In Progress`, `Testing`, `Completed`).
- **Tasks:** Create and manage tasks with titles, descriptions, priorities, due dates, and checklists.

## Setup

1. Ensure you have an active **TitaPro** account.
2. Install or enable the **TitaPro** plugin (configured to connect to `https://pm-mcp.timentask.com/sse` via `.mcp.json`).
3. When prompted on your first request, complete the **OAuth** sign-in flow to authorize ChatGPT to access your TitaPro workspace.

No local installation, API keys, or manual environment configuration is required.

## How to Use

Once connected, ask ChatGPT to perform actions in TitaPro using natural language. For example:

- **Create a workspace:** `Create a workspace named "Product Launch" in TitaPro with the description "Workspace for Q1 launch planning."`
- **Create a project:** `Create a project called "Website Redesign" inside the "Product Launch" workspace.`
- **Create a list:** `Create a list named "Sprint 1 Backlog" inside the "Website Redesign" project.`
- **Create a workflow:** `Create a workflow in TitaPro with statuses in order: Open, In Progress, Testing, Completed.`
- **Create a task:** `Create a task titled "Finalize landing page copy" in the "Sprint 1 Backlog" list with priority "High", due date "2026-12-31", and checklist items: "Draft hero copy", "Update pricing table", "Proofread final text".`

## Support & Legal

- **Website:** https://titapro.com
- **Support:** support@titapro.com
- **Privacy Policy:** https://titapro.com/privacy-policy
- **Terms of Service:** https://titapro.com/terms-of-service
- **Developer:** Aryavrat Infotech Pvt Ltd
