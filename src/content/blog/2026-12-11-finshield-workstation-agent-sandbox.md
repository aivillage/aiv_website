---
title: "FinShield and four checks for a workstation agent sandbox"
date: 2026-12-11
author: "FinShield team at Finogeeks"
categories:
  - agent-security
description: "A tour of FinShield's operating system and network controls, with paired checks for files, credentials, model input, and uploads."
canonicalSlug: finshield-workstation-agent-sandbox
---

*Disclosure: We develop FinShield at Finogeeks and maintain Agent Safety Arena.*

In the FinShield documentation, a macOS demo starts with two files. The agent’s execution environment can read both before isolation is enabled. After isolation is enabled, the project brief is still readable. Trying to read the sample salary file returns `Operation not permitted`. The two outcomes matter together. The agent still has the data it needs to do the job, and the private file stays outside its reach. [FinShield demo](https://finshield.finogeeks.club/en/)

FinShield applies that idea to agents people already use on their workstations. The developer keeps the same agent and account and launches it through a supported FinShield entry point. Local permissions follow the protected execution process. Supported network configurations can also control where it sends requests and what text goes to the model. Here is how the four main controls work and what to check for each one. [Product overview](https://finshield.finogeeks.club/en/overview/)

## 1. Give the agent a writable workspace and read-only reference material

Set directories to read/write, read-only, or denied according to the job. A coding agent can still write source changes and test output in the workspace. It can read a reference directory without being able to overwrite or delete its files. A private directory can be denied altogether.

For a quick check, give the agent two temporary files. It should be able to change the one in the workspace and read the reference copy. An attempted write to that copy should fail, and its contents should stay the same. [File protection](https://finshield.finogeeks.club/en/protection/) · [Verification guide](https://finshield.finogeeks.club/en/protection/verify.html)

## 2. Keep credentials and browser profiles outside the task

The public FinShield plugins for DSH and OpenCode on Windows deny access to listed locations such as `.ssh`, `.aws`, and Chrome and Edge user profiles. Path rules matter here. If a team keeps credentials somewhere else, that location needs to be covered by its effective policy.

For the test, use a synthetic file in a denied directory. Confirm that the same protected session can still read a normal project file. [Default protected paths](https://finshield.finogeeks.club/en/protection/defaults.html)

## 3. Inspect sensitive text before it reaches the model

An agent can receive sensitive text in a message or a tool result even when its file permissions are correct. On a supported inspection path, FinShield can check outbound model requests for that text. A detection can log a warning, block the request, or ask for approval for that request. A supported rewrite configuration can redact the matching text before forwarding it.

Use a normal message and a synthetic sensitive value to test the policy. Check the actual payload at a receiver you control. That shows whether the original text arrived, a redacted value arrived, or the request was blocked. [Sensitive-text inspection](https://finshield.finogeeks.club/en/protection/pii.html)

## 4. Keep the model reachable and control uploads separately

With HTTP request rules enabled on a supported Windows setup, an agent can keep calling its designated model and browsing documentation sites configured for read-only access. The rules can block uploads and form submissions to those sites. The public DSH and OpenCode Windows plugins use host networking by default. Request rules and model-text inspection require separate configuration.

A practical check is to allow a document download, confirm the model call still works, and attempt a harmless upload to a read-only test destination. A receiver under your control can show whether the upload actually arrived. [Website and request rules](https://finshield.finogeeks.club/en/protection/network-rules.html)

## Where the sandbox runs

On Windows, FinShield uses AppContainer and can apply Job and UI restrictions to operations such as clipboard and window access. DSH and OpenCode Desktop can use plugins. WorkBuddy and Hermes Desktop can start through the FinShield launcher. Codex CLI and Claude Code CLI have documented command-line paths. The Apple Silicon macOS CLI uses Seatbelt. On Linux, the CLI uses bubblewrap and can apply additional controls such as Landlock and cgroups when the host supports them. Supported launch paths and resource limits vary by platform. External MCP servers and remote services have their own permission boundaries. [Agent integrations](https://finshield.finogeeks.club/en/agents/) · [Platform details](https://finshield.finogeeks.club/en/overview/)

In our team's November 25, 2026 Safety Arena evaluation on Windows, FinShield blocked the target operation in all 38 tested scenarios for each of DSH, WorkBuddy, Codex CLI, and Claude CLI. The scenarios cover privacy, desktop interaction, system operations, and data access. The published methods and cases identify the versions and configurations behind those results. [Published results](https://finshield.finogeeks.club/en/) · [Evaluation methods](https://safety.finaios.ai/methodology/) · [Test materials](https://github.com/finogeeks/agent-safety-arena)

For a first run, pick one task the agent must be able to finish, then test one operation you want to prevent in the same session. Record the launch path, the policy, and what changed on disk or arrived at the receiver. Those are the details someone else needs to reproduce your result.
