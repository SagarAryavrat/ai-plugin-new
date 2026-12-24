# TitaPro MCP Plugin — Review Test Cases

> **Note:** Before publishing publicly, remove plaintext credentials from any publicly distributed bundle or keep test credentials strictly in OpenAI's private submission form fields. Ensure `brightpathsolutions@mailinator.com` is a dedicated QA/sandbox account with no real customer data.

## Test Account Credentials (OAuth)
- **Email:** `brightpathsolutions@mailinator.com`
- **Password:** `Test#54321`
- **MCP Server URL:** `https://pm-mcp.timentask.com/sse`

---

## 1. Positive Test Cases

| TC ID | Module | Test scenario | Test steps | Expected result |
| --- | --- | --- | --- | --- |
| TC-P01 | Workspace | Create workspace through ChatGPT | 1. Ask ChatGPT to create a workspace. 2. Provide workspace name and description. 3. Verify in the application. | Workspace should be created successfully with the correct name and description. |
| TC-P02 | Project | Create project inside workspace | 1. Ask ChatGPT to create a project. 2. Specify the existing workspace. 3. Verify project details. | Project should be created under the correct workspace. |
| TC-P03 | List | Create list inside project | 1. Ask ChatGPT to create a list. 2. Specify the existing project. 3. Verify in the project. | List should be created under the correct project. |
| TC-P04 | Workflow | Create workflow statuses | 1. Ask ChatGPT to create a workflow. 2. Provide statuses: Open, In Progress, Testing, Completed. 3. Verify workflow configuration. | All workflow statuses should be created correctly and in the requested order. |
| TC-P05 | Task | Create task with description and checklist | 1. Ask ChatGPT to create a task. 2. Provide task title, description, priority, due date and checklist. 3. Verify task details. | Task should be created in the correct list with all requested information. |

---

## 2. Negative Test Cases

| TC ID | Module | Test scenario | Test steps | Expected result |
| --- | --- | --- | --- | --- |
| TC-N01 | Workspace | Create workspace without mandatory name | 1. Ask ChatGPT to create a workspace. 2. Do not provide a workspace name. | System should request the missing name or show proper validation. No blank workspace should be created. |
| TC-N02 | Project | Create project with invalid workspace | 1. Ask ChatGPT to create a project. 2. Provide a workspace name that does not exist. | System should identify the invalid workspace and should not create the project under an incorrect workspace. |
| TC-N03 | List | Create list with invalid project | 1. Ask ChatGPT to create a list. 2. Provide a non-existing project name. | System should report that the project does not exist. No incorrectly linked list should be created. |
| TC-N04 | Workflow | Create workflow with duplicate statuses | 1. Ask ChatGPT to create a workflow. 2. Provide statuses: Open, Testing, Open, Completed. | System should handle duplicate statuses according to validation rules and should not create unintended duplicate statuses. |
| TC-N05 | Task | Create task with invalid details | 1. Ask ChatGPT to create a task. 2. Provide an empty title or invalid due date. 3. Verify task creation. | System should reject invalid mandatory data or request correction. No incomplete or incorrectly saved task should be created. |

---

## Sample Prompts (Optional Reference for Reviewers)

### Positive
- **TC-P01 (Workspace):** `Create a workspace named "QA Review Workspace" in TitaPro with the description "Workspace for ChatGPT MCP plugin review."`
- **TC-P02 (Project):** `Create a project called "Website Launch" inside the "QA Review Workspace" workspace in TitaPro.`
- **TC-P03 (List):** `Create a list named "Sprint 1 Backlog" inside the "Website Launch" project in TitaPro.`
- **TC-P04 (Workflow):** `Create a workflow in TitaPro with the following statuses in order: Open, In Progress, Testing, Completed.`
- **TC-P05 (Task):** `Create a task titled "Finalize landing page copy" in the "Sprint 1 Backlog" list with description "Review hero and pricing sections", priority "High", due date "2026-12-31", and checklist items: "Draft hero copy", "Update pricing table", "Proofread final text".`

### Negative
- **TC-N01 (Workspace):** `Create a new workspace in TitaPro.`
- **TC-N02 (Project):** `Create a project called "Orphan Project" inside the workspace "NonExistent-Workspace-999999" in TitaPro.`
- **TC-N03 (List):** `Create a list called "Invalid List" inside the project "NonExistent-Project-999999" in TitaPro.`
- **TC-N04 (Workflow):** `Create a workflow in TitaPro with the statuses: Open, Testing, Open, Completed.`
- **TC-N05 (Task):** `Create a task in the "Sprint 1 Backlog" list with an empty title and due date "invalid-date".`
