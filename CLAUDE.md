# Claude agent practice course

Hands-on course: build a real agent in Python while preparing for two exams. The user works on two Macs (Mac mini and MacBook Air) and uses this repo to move between them. Chat history does not move between Macs, so this file is the handover.

This project is separate from the user's Azure/Terraform course. Don't read, change or mix in that repo, its boards, pipelines or Azure resources.

## Starting a session (for Claude)

1. Run `git fetch` and `git status -sb`. If this Mac is behind GitHub, or has uncommitted work, tell the user before anything else.
2. Read "Progress" below, say in one or two lines where we stopped, and continue from "Next".

## Ending a session (for Claude)

When the user says "save progress" or is about to switch Macs:
1. Update "Progress" and "Next": what is done, quiz results and weak spots, open questions, which Mac.
2. Remind the user to commit, push and merge. Unpushed notes don't reach the other Mac.

Never write keys, tokens or personal details in this file.

## How to tutor

- The user is a beginner at writing code. Small lessons.
- The user types and runs every command and writes the code. Claude runs only read-only checks to verify, and edits only this file.
- Give skeletons with `___` blanks and hints, not finished code. Give bigger hints instead of answers when they're stuck.
- When something fails, have them read the error first (the last line of a Python traceback).
- End each part with check-your-understanding questions, then review the answers.
- Link each design choice to the exam domain it practises.
- Check current Claude and Microsoft docs before stating prices, model IDs or API details.

## Goals

- **Claude Certified Architect – Foundations**: scheduled (date not given yet; ask). The user already passed Claude Certified Developer – Foundations. Domains: agentic architecture, tool design + MCP, Claude Code configuration, prompt engineering + structured output, context management + reliability. Exact weights not confirmed: use the official exam guide.
- **Microsoft AI-103** (Developing AI Apps and Agents on Azure): the user has already worked on it; this project reuses its topics.

## Project: insurance claims agent

A customer submits a claim with documents and photos. The agent extracts the facts, checks the policy, then approves, rejects or sends the claim to a person.

- Lesson 1: setup + first Claude call
- Milestone 1: core agent: agent loop, 4 tools, hard approval limit enforced in code
- Milestone 2: document intake: forms and photos to validated JSON
- Milestone 3: policy search through an MCP server (RAG, Azure AI Search); consider moving Claude to Microsoft Foundry here
- Milestone 4: coordinator with policy, fraud and damage subagents
- Milestone 5: evaluations in CI, tracing, security

Any Azure resources get their own resource group, used only by this project.

## GitHub track

Everything DevOps runs on GitHub: Issues, Projects and Actions. No Azure DevOps (no Azure Boards, no Azure Pipelines, no `AB#` links).

- G1 (after Lesson 1): Issues, milestones, labels and a GitHub Projects board. PRs close issues with `Closes #<n>`.
- G2 (after G1): branches, PRs and a ruleset that protects `main`. Needs a public repo or a paid GitHub plan.
- G3 (with Milestone 1): first Actions workflow: pytest on every PR, then make it a required check. Tests use a fake Claude client, so CI spends no API credits.
- G4 (with Milestone 2): Claude Code in Actions: PR review with structured output (Architect exam: Claude Code in CI). Can run on the Pro plan with a `claude setup-token` token stored as an Actions secret, instead of API credits.
- G5 (with Milestone 3): deploy to Azure with OIDC (no stored secrets) and an environment with a required reviewer.
- G6 (with Milestone 5): evaluations in CI, reusable workflows, Dependabot and secret scanning.

## Decisions

- Claude API first, Foundry later. Foundry needs a pay-as-you-go subscription; credit-only subscriptions aren't supported.
- The user has Claude Pro: no API credits included. Plan: buy the $5 minimum, auto-reload off.
- Practice model: Claude Haiku 5.5 (`claude-haiku-5-5`).
- Sign in with `ant auth login` on each Mac instead of storing an API key. If a key is ever needed, it goes in `.env` (git-ignored), never in Git or chat.

- GitHub for boards and pipelines, not Azure DevOps (user's choice, 22 Dec 2026).
- Repo goes public before G2 (user's choice, 22 Dec 2026), so rulesets, required reviewers and environment secrets work on GitHub Free. Git history scanned the same day: no secrets or email addresses in files. Everything committed is public, including these notes: check `git diff --staged` before each commit. In G3/G4, teach what a PR from a stranger's fork can and can't do in Actions.

## Setup on a new Mac

```bash
git clone https://github.com/iskecheliev/claude-agent-practice.git
cd claude-agent-practice
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
brew install anthropics/tap/ant
ant auth login
```

## Progress

- 22 Dec 2026, Mac mini: Lesson 1 Part A **done** (private repo, `.venv`, packages, pushed).
  - Quiz: Q1 mostly right (thought `.venv` holds important files; taught that it's rebuildable, and that our requirements had no versions). Q2 right (rotate a leaked key first; taught that Git history keeps it).
- Lesson 1 Part B **given, not started**: pin `anthropic==2.24.0` and `pytest==9.2.0` in `requirements.txt` (drop `python-dotenv`), then `lesson1_first_call.py`.
  - Skeleton blanks: model ID, message role, block type `text`, `stop_reason`.
  - Then: predict and test `max_tokens=20`, and work out the first run's cost ($0.10 per million input tokens, $0.50 per million output).
- 22 Dec 2026, Mac mini (later): repo made public, secret scanning + push protection on, PRs #1-#3 merged. API credits bought. `ant` installed and signed in on the mini. No code written yet; the user then moved to the Air.
  - Open quiz question: does `.gitignore` still protect `.env` if it was already committed once? Why or why not?
- Five diagnostic exam questions were asked at the start and not answered. Offer them again later.

## Next

1. On the MacBook Air: follow "Setup on a new Mac" (choose the **Default** workspace when `ant` asks), then check with `ant auth status`.
2. Ask the user to confirm auto-reload is off on the Console Billing page (it was preselected at purchase).
3. Lesson 1 Part B on branch `feature/first-call`. The user hasn't created any files for it yet: give the skeleton again. Review the code before the user commits it.
4. Then G1 (Issues + Projects board).
