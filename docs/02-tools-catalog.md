# Tools Catalog

> **Source:** [`ee/lib/ai/catalog/built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb)

All tools verified against the source. Tool names are case-sensitive — use exactly as shown.

---

## Issues

| Tool | Description | Writes? |
|---|---|---|
| `get_issue` | Get a single issue | No |
| `list_issues` | List issues in project | No |
| `create_issue` | Create a new issue | **Yes** |
| `update_issue` | Update title, description, labels, weight, state | **Yes** |
| `get_issue_note` | Get a single comment | No |
| `list_issue_notes` | Get all comments | No |
| `create_issue_note` | Post a comment (quick actions allowed) | **Yes** |
| `gitlab_issue_search` | Search issues in project or group | No |

---

## Merge Requests

| Tool | Description | Writes? |
|---|---|---|
| `get_merge_request` | Get MR details | No |
| `list_merge_request_diffs` | Get diffs of changed files | No |
| `list_all_merge_request_notes` | List all MR comments | No |
| `build_review_merge_request_context` | Get comprehensive MR context for review | No |
| `create_merge_request` | Create a new MR | **Yes** |
| `update_merge_request` | Update title, target branch, state | **Yes** |
| `create_merge_request_note` | Post MR comment (**no quick actions**) | **Yes** |
| `post_duo_code_review` | Post a Duo Code Review to MR | **Yes** |
| `gitlab_merge_request_search` | Search MRs | No |

---

## Work Items (Issues, Tasks, Epics via API v2)

| Tool | Description | Writes? |
|---|---|---|
| `get_work_item` | Get a work item | No |
| `list_work_items` | List work items | No |
| `create_work_item` | Create work item (**no quick actions, no parent link**) | **Yes** |
| `update_work_item` | Update work item (**no quick actions**) | **Yes** |
| `create_work_item_note` | Post comment (**no quick actions**) | **Yes** |
| `get_work_item_notes` | Get all comments | No |

---

## Epics

| Tool | Description | Writes? |
|---|---|---|
| `get_epic` | Get a single epic | No |
| `list_epics` | Get all epics in group | No |
| `create_epic` | Create a new epic | **Yes** |
| `update_epic` | Update existing epic | **Yes** |
| `get_epic_note` | Get a single epic comment | No |
| `list_epic_notes` | Get all epic comments | No |

---

## Repository & Files

| Tool | Description | Writes? |
|---|---|---|
| `get_repository_file` | Get file contents from remote repo (by path + ref) | No |
| `list_repository_tree` | List files and directories in remote repo | No |
| `read_file` | Read a file in the executor workspace | No |
| `read_files` | Read multiple files in one call | No |
| `edit_file` | Edit an existing file in workspace | **Yes** |
| `create_file_with_contents` | Create a new file in workspace | **Yes** |
| `find_files` | Find files matching a pattern recursively | No |
| `list_dir` | List files in a directory | No |
| `grep` | Search for text patterns | No |
| `mkdir` | Create a directory | **Yes** |

---

## Commits & Branches

| Tool | Description | Writes? |
|---|---|---|
| `get_commit` | Get commit details | No |
| `list_commits` | List commits | No |
| `get_commit_diff` | Get diff for a commit | No |
| `get_commit_comments` | Get comments on a commit | No |
| `gitlab_commit_search` | Search commits | No |
| `create_commit` | Create a commit with multiple file actions | **Yes** |

---

## CI/CD & Pipelines

| Tool | Description | Writes? |
|---|---|---|
| `ci_linter` | Validate CI/CD YAML | No |
| `get_job_logs` | Get trace for a job | No |
| `get_pipeline_errors` | Get logs for failed jobs in MR pipeline | No |
| `get_pipeline_failing_jobs` | Get IDs of failed jobs | No |
| `run_tests` | Execute test commands | **Yes** |

---

## Vulnerabilities & Security

| Tool | Description | Writes? |
|---|---|---|
| `list_vulnerabilities` | List security vulnerabilities | No |
| `get_vulnerability_details` | Get full details for a vuln | No |
| `dismiss_vulnerability` | Dismiss with reason | **Yes** |
| `confirm_vulnerability` | Confirm as real | **Yes** |
| `revert_to_detected_vulnerability` | Revert to detected state | **Yes** |
| `update_vulnerability_severity` | Update severity | **Yes** |
| `create_vulnerability_issue` | Create issue linked to vuln | **Yes** |
| `link_vulnerability_to_issue` | Link issue to vuln | **Yes** |
| `link_vulnerability_to_merge_request` | Link MR to vuln | **Yes** |
| `list_security_findings` | List ephemeral security findings | No |
| `get_security_finding_details` | Get security finding details | No |
| `post_sast_fp_analysis_to_gitlab` | Post FP analysis result | **Yes** |

---

## Search

| Tool | Description |
|---|---|
| `gitlab_blob_search` | Search file contents |
| `gitlab_wiki_blob_search` | Search wiki |
| `gitlab_note_search` | Search notes/comments |
| `gitlab_milestone_search` | Search milestones |
| `gitlab__user_search` | Search users |
| `gitlab_group_project_search` | Search projects in group |
| `gitlab_documentation_search` | Search GitLab docs |

---

## Project, API & Audit

| Tool | Description |
|---|---|
| `get_project` | Fetch project details |
| `get_current_user` | Get current user info |
| `gitlab_api_get` | Read-only GET to any REST API endpoint |
| `gitlab_graphql` | Read-only GraphQL queries (no mutations) |
| `get_wiki_page` | Get wiki page |
| `list_project_audit_events` | List project audit events |
| `list_group_audit_events` | List group audit events |
| `list_instance_audit_events` | List instance audit events |

---

## Planning (internal task manager)

| Tool | Description |
|---|---|
| `create_plan` | Create a task list |
| `get_plan` | Get current tasks |
| `add_new_task` | Add a task |
| `remove_task` | Remove a task |
| `set_task_status` | Set task status |
| `update_task_description` | Update task description |

---

## Commands

| Tool | Description |
|---|---|
| `run_command` | Run bash command (no git) |
| `run_git_command` | Run git command |
| `extract_lines_from_text` | Extract specific lines from text |
| `get_previous_session_context` | Get context from previous session |

---

## Known limitations

| Tool | Limitation |
|---|---|
| `update_issue` | Cannot set `health_status` (REST API limitation) |
| `create_merge_request_note` | Quick actions forbidden (blocked in tool definition) |
| `create_work_item_note` | Quick actions forbidden |
| `create_work_item` | Cannot set parent — no `parent_id` parameter; hierarchy broken |
| `update_work_item` | Cannot link to parent |
| `gitlab_graphql` | Read-only — cannot execute mutations like `addWorkItemLink` |
| `run_command` | No git commands — use `run_git_command` instead |

## Choosing between `get_repository_file` and `read_file`

| Tool | When to use |
|---|---|
| `get_repository_file` | Reading files from the **remote GitLab repo** by path and ref |
| `read_file` | Reading files in the **executor workspace** (after checkout/write) |

For flows that don't check out code, always use `get_repository_file`.

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._