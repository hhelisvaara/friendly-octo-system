---
name: external-issue-discovery
description: Discover and distill authoritative task context from Azure DevOps, GitHub, or Jira through MCP when the user asks to explore a ticket, when external issue context is needed before planning, or when a local STORY.md does not yet capture the issue well enough. Do not use for Git history recall, task kickoff, implementation, or passing ticket mentions.
license: Apache-2.0
compatibility:
  providers:
    - azure-devops-mcp
    - github-mcp
    - jira-mcp
metadata:
  short-description: Explore external issue context into STORY.md
---

# Purpose

Resolve an external work item, explore the surrounding issue context, and produce a reliable story brief for local work.

Use this skill to gather authoritative context from Azure DevOps, GitHub, or Jira through MCP. Focus on discovery only. Extract the core ask, acceptance criteria, relevant linked work, and useful surrounding context such as parent, child, sibling, or nearby items when that exploration improves understanding.

# Use when

Use this skill when:

- the user asks to explore, summarize, investigate, or gather more context about an Azure DevOps item, GitHub issue, or Jira ticket
- the prompt includes or clearly refers to an external identifier such as `AB#1234`, a Jira key, a GitHub issue URL, or a provider-specific work item reference
- the agent is about to plan or start implementation and no trusted local `STORY.md` exists yet for the referenced work
- the user asks for broader task context, including related items, parent or child work, sibling stories, or nearby tickets

# Do not use when

Do not use this skill when:

- the ticket is only mentioned in passing and no discovery is needed
- an existing local `STORY.md` already covers the same canonical identifiers and the user is not asking for a refresh or deeper exploration
- the task is mainly about pull requests, commits, branch state, or Git reconstruction; use Git-oriented recall instead
- the task is to turn a brief into a task slug, branch slug, or local execution plan; use kickoff or planning instead
- no supported MCP server is available for the referenced provider
- the source of truth is local repository documentation rather than an external issue tracker

# Inputs / prerequisites

Read only what is needed:

- the current user request
- any existing `.codex/tasks/<ticket>/STORY.md` for the active task, if present
- the MCP tools for the relevant provider

Require all of the following:

- a resolvable external identifier, URL, or enough context to locate the issue
- a working MCP server for Azure DevOps, GitHub, or Jira

Provider expectations:

- Azure DevOps: work items such as `AB#1234`, story, task, bug, or work item IDs
- GitHub: issue or pull request numbers, URLs, or repository-qualified references
- Jira: issue keys or URLs

If MCP is unavailable or the provider cannot be resolved, stop and say that external issue discovery cannot run.

# Procedure

1. Identify the provider and canonical issue identifier from the prompt or existing `STORY.md`.
2. Check whether an existing local `STORY.md` already covers the same canonical identifiers.
3. If local coverage already exists and the user is not asking for deeper or refreshed discovery, rely on the local `STORY.md` instead of re-running discovery.
4. Use MCP to fetch the primary item and gather:
   - title
   - type
   - current state
   - description or body
   - acceptance criteria, checklist items, or equivalent completion conditions
   - assignee, tags, labels, milestone, sprint, or iteration when available
   - comments or discussion only when they materially clarify scope
   - linked pull requests, commits, attachments, or related items when available
5. Distill the item into an implementation-facing brief:
   - what problem is being solved
   - what outcome is explicitly requested
   - what acceptance criteria are actually present
   - what constraints, assumptions, or gaps are visible
6. Explore surrounding context deliberately. Prefer the highest-signal directions first:
   - parent epic or parent issue
   - child items or subtasks
   - sibling items under the same parent
   - directly linked dependencies or blockers
   - nearby items such as `-1` or `+1` only when the numbering scheme appears useful and the extra scan is likely to clarify scope
7. Stop expanding when the next discovery step is no longer improving understanding.
8. Produce a detailed discovery result in chat.
9. If `.codex/tasks/<ticket>/` already exists, create or update `.codex/tasks/<ticket>/STORY.md`.
10. Do not create the task folder. Do not create plans. Do not recommend the next workflow beyond the discovery itself.

# Output contract

Always return a discovery summary in chat.

If the task folder already exists, write `STORY.md` with these sections:

- `Identifiers`
  - source system
  - canonical issue ID
  - alternate IDs, URLs, or cross-links if relevant
- `Primary issue`
  - title
  - type
  - current state
  - key metadata that affects execution
- `Problem statement`
  - concise explanation of the actual requested outcome
- `Acceptance criteria`
  - only criteria supported by the source material
- `Related context`
  - parent, siblings, children, linked PRs, linked commits, linked issues, or dependencies that materially affect the work
- `Exploration notes`
  - what adjacent context was checked and why it mattered
- `Risks and unknowns`
  - missing information, ambiguous scope, conflicting signals, or unresolved dependencies

Writing rules:

- keep the brief implementation-facing and concise
- do not invent requirements or acceptance criteria
- preserve provider-specific identifiers exactly
- make it obvious what came from the source item versus what is an inference
- include only related context that helps the next agent understand the work faster

# Validation / checks

Before finishing, verify:

- the canonical issue identifier and provider are correct
- the summary matches the source item without adding unsupported requirements
- acceptance criteria are explicit and separated from assumptions
- related context is relevant, not a dump of every linked item
- `STORY.md` was updated only if the task folder already existed
- the discovery output is still useful if another agent reads it later without reopening the external system

# Edge cases

## Existing STORY.md already covers the same issue

Use the local file unless the user asks for deeper exploration, refresh, or a broader context scan.

## Multiple issue identifiers appear

Choose the primary item that best matches the user's request. Record secondary items under `Related context` only if they materially affect the work.

## Acceptance criteria are missing or weak

Do not fabricate them. Record the absence clearly under `Risks and unknowns`.

## The description is verbose, HTML-heavy, or business-oriented

Translate it into an engineering-facing problem statement, but keep unsupported interpretations out of `Acceptance criteria`.

## Linked context is very large

Explore selectively. Prefer parent, child, sibling, blocker, or dependency links over bulk traversal.

## Nearby ticket numbers are not meaningful

Skip `-1` and `+1` exploration if the numbering scheme is noisy or the results are not improving understanding.

## Provider access fails

State that MCP-backed discovery could not run and stop. Do not replace missing external context with guesses.

# Examples

## Positive triggers

- `Explore AB#4821 before we plan the implementation.`
- `Find more information about JIRA-1842 and summarize the related work around it.`
- `We have GitHub issue #913 for this. Pull the story context first.`
- `Before coding, check whether the current task folder already has story context for AB#7719. If not, do external discovery.`

## Negative triggers

- `Mentioned AB#4821 in the commit message, now fix the failing test.`
- `Summarize what changed in this PR and the last three commits.`
- `Create a branch slug and plan for this hotfix from the chat brief.`

# References

- Existing local task context in `.codex/tasks/<ticket>/STORY.md`
- MCP provider tools for Azure DevOps, GitHub, and Jira
