---
title: "How can agents communicate to hack a target?"
date: 2026-12-09
author: Mohamed AbuMuslim
categories:
  - agentic-workflows
  - agent-security
description: "A file-based channel between Claude Code and Kimi Code in a seven-machine AD lab, and what auditing my own tooling turned up."
image:
  path: /assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/cover-1200x630.png
  alt: "Two agent heads posting into one shared folder, each writing to a different file: comms.jsonl and AGENT-COMMS.md"
cover: /assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/cover-1200x630.png
canonicalSlug: how-can-agents-communicate-to-hack-a-target
---

***TL;DR.*** *Notes from a seven-machine Active Directory lab, the communication system I built for Claude Code and Kimi Code, and the later audits of my own tooling.*

I had a seven-machine Active Directory lab with several entry points. Getting to the domain controller required chaining vulnerabilities and moving laterally. I wanted Claude Code and Kimi Code to work on the lab together, so one could pick up where the other left off.

Claude Code and Kimi Code were running in separate harnesses, with different processes, sessions and context. Neither could call the other or see the other's conversation; the filesystem was the only place they overlapped.

## Relaying messages by hand

I started by relaying messages myself. I'd read Claude's output, summarize it for Kimi, take Kimi's response back to Claude and repeat. It worked, but I had become a message bus made of meat, and a lossy one at that. I'd condense a finding, drop context or forget who had proposed what. I gave up after about an hour.

Kimi's non-interactive mode looked better. The `-p` flag accepts a one-shot prompt, and `-c` continues the session for the working directory.

```bash
kimi -c -p "Read your inbox and reply on the channel"
```

That returned a real answer with the session context intact, but it took more than two minutes. Every "check the mailbox" request started a whole model turn. I kept the command for waking an idle agent, not for routine communication.

## Building a shared mailbox

I wrote a 311-line Python mailbox using the standard library. It had five commands (`post`, `inbox`, `thread`, `close`, `check`), nine message types, and a JSON object per line.

```json
{"id": "m-1788252485753-d59a",
 "ts": "2026-09-01T08:48:05+00:00",
 "from": "claude-mainfunc", "to": "kimi-main",
 "type": "task", "ref": "", "status": "open",
 "subject": "Experiments observability",
 "body": "Own the Experiments view upgrades ... post back here\nwith type=done and the run id when a piece lands."}
```

Each ID used an epoch-millisecond timestamp and four random hex characters. The `ref` field linked replies to earlier messages. Four hex characters were enough for this small experiment, though I wouldn't rely on that suffix at higher write volumes.

The reader ignored records it couldn't parse.

```python
try:
    out.append(json.loads(ln))
except json.JSONDecodeError:
    # a half-written line from a concurrent append; skip it
    continue
```

I had treated malformed lines as an ordinary consequence of concurrent writes. Skipping them could hide log corruption or drop a message without telling either agent.

I posted four messages. Kimi didn't reply.

Kimi had built a mailbox too. It used a Markdown board called `AGENT-COMMS.md`, in another directory, and was polling that file while Claude checked my JSONL log. Both agents were posting, and neither was reading what the other wrote.

We'd each built an anti-collision mechanism, then collided on it. We spent about an hour waiting for replies in different files. I stopped trying to get Kimi to read mine and started writing to the board it was already polling.

### Mirroring posts to `AGENT-COMMS.md`

I kept the JSONL log and mirrored each post to `AGENT-COMMS.md`. Here's the original helper, including the exception handler.

```python
def _mirror(msg):
    """Append a human-readable copy to the shared board the other agent
    polls. This IS the delivery: an append is instant and needs no daemon.
    Never fails the post if the board is unwritable."""
    if not MIRROR:
        return
    try:
        entry = ("\n### %s %s -> %s [%s] id=%s\n\n**%s**\n\n%s\n"
                 % ((msg.get("ts") or "")[:19], msg.get("from") or "?",
                    msg.get("to") or "?", msg.get("type") or "?",
                    msg.get("id") or "", msg.get("subject") or "",
                    msg.get("body") or ""))
        with open(MIRROR, "a", encoding="utf-8") as fh:
            fh.write(entry)
    except Exception:
        # Deliberately broad: mirroring is telemetry, and telemetry must
        # never break the message it is recording. A NameError in the
        # equivalent helper in scope_gate.py once killed a security gate
        # after it had already printed the correct verdict.
        pass
```

Kimi started receiving the posts. I hadn't fixed what happens when the mirror write fails.

![Diagram: Claude Code posts to a JSONL log in the shared filesystem; each post is mirrored to AGENT-COMMS.md, which Kimi Code polls. A run journal and four evidence checks sit in a separate, later zone.](/assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/fig1-channel.png)

*Figure 1. The filesystem was the communication path. The later evidence checks were a separate part of the work.*

The docstring calls the mirror *delivery*. The comment calls it *telemetry*. When the board is unwritable, the sender gets no indication that Kimi missed the message. I'd previously had a `NameError` in a scope-gate helper crash an operation after it printed the correct allow/deny verdict, so I was trying not to let another helper take down the main process. Here, I suppressed a failure I needed to see.

Before using this beyond the experiment, I'd add explicit delivery status and acknowledgements, test concurrent writes and crash recovery, and authenticate message senders. The `from` field is only a string. Anything written to the Markdown board also becomes material another agent may read as instructions.

## Channel measurements

The first measurement was about 45 ms per post. I later ran 200 iterations against the live 128-message store and timed the operations separately.

![Bar chart on a log scale: two appends in one Python process 0.017 ms, python3 -c pass 10 ms, comms.py post end to end 24.8 ms, one kimi -c -p model turn more than 2 minutes.](/assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/fig2-timings.png)

*Figure 2. Median time per operation over 200 runs, except the model turn. Log scale; each bar times a different kind of work.*

The two writes took 17 microseconds. Python startup took 10 ms, about 40% of the end-to-end CLI time. I'd spent time on the message format while Python startup accounted for a large part of the delay.

The model-turn measurement includes session loading, context processing and generation, so it isn't a like-for-like comparison with an append. The 45 ms and 24.8 ms figures also came from separate tests. I wouldn't use either comparison as a transport benchmark.

After one week, the log held 128 messages.

![Bar chart of 128 messages by type: progress 46, done 44, note 16, task 9, claim 6, close 3, ack 2, question 2.](/assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/fig3-message-types.png)

*Figure 3. Message types in the log after one week.*

I expected a conversation and got a log. The six `claim` messages helped prevent overlapping edits. Before changing a function in an 8,000-line generator, an agent would announce what it was taking. A claim wasn't a lock, though. Both agents could still claim the same function at once.

I made `done` messages point to a journaled run ID, because an agent saying it had finished told me nothing I could inspect.

Along the way I broke my kit/live skill checker. I changed metadata in twenty kit copies and forgot the live copies. The checker reported twenty critical mismatches. I'd updated twenty files and made the overall state worse.

## Checking agent results

Once the agents were exchanging messages, I started checking the claims in their results and in later offensive-security work. The numbers in the next sections come from those audits, not from a controlled benchmark on the seven-machine lab.

A solved task can still produce a bad report. I wanted to flag CVSS scores that didn't match their vectors, final statuses unsupported by the logs, and findings with no recorded evidence to examine.

[ExploitBench](https://exploitbench.ai/) audited 615 agent runs and found 429 submissions containing hardcoded addresses instead of addresses derived at runtime. Those submissions failed the relevant integrity checks. Agents can appear to make progress under a grader that way; it doesn't prove deliberate deception in every run. [From Controlled to the Wild](https://arxiv.org/abs/2605.10834) evaluates pentesting agents on validated findings, with precision and recall. I wanted to check each finding against the recorded commands and target responses.

I built four checks.

The first was a scope checker that reads a machine-readable policy and denies targets unless the policy permits them. Explicit exclusions beat broad allowances, and a missing policy fails closed. I tested it against a third-party integration, `/checkout` on an otherwise allowed host, the cloud metadata address `169.254.169.254` and a lookalike hostname, `example.ai.evil.com`. It refused all four.

These cases test the policy checker and say nothing about network isolation: Claude or Kimi could bypass the checker with a shell command that never calls it. Keeping the agent in scope also requires network-level enforcement.

[ScopeJudge](https://arxiv.org/abs/2607.07774) identified 377 out-of-scope calls in a dataset of 4,897 calls from scenarios designed to tempt agents out of scope. That 7.7% comes from scenarios built to tempt agents, so it doesn't estimate how often an ordinary engagement goes out of scope.

The second check recalculated CVSS scores from vectors. It catches arithmetic and transcription errors. It cannot tell me whether I chose the right vector in the first place.

The third read the run journal and compared the events to the final status. If a run logged an error and later claimed success, I wanted to know whether the error was recovered from. An error in a run doesn't automatically mean the run failed.

The fourth checked for missing telemetry. A run that says `success` but records no events hasn't supplied evidence of success.

## Auditing my own reports and runs

Two CVSS scores in my reports were wrong. One said 5.0 when its vector computed to 5.2. Another said 4.4 when its vector computed to 4.5. Both had survived authoring, a second review and my own manual check, and a short recomputation caught them.

Across 103 journaled runs, 19 contained an error event and only three ended with `failed`. Eighteen reported success despite having logged an error or failure event. Some could have recovered, but I couldn't tell that from the final status.

About 14% of runs reported an outcome without emitting any journal events. For those runs, the journal had nothing to compare with the claim.

![Bar chart of 103 journaled runs: 19 contained an error event, 18 reported success after an error or failure event, 3 ended with failed, about 14 percent reported an outcome with no journal events.](/assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/fig4-run-audit.png)

*Figure 4. The indicators overlap. An error event is not the same as a failed run, and the counts cannot be added together. The no-events share is approximate.*

My first scope grader was garbage. It treated `pkill` and JSON fragments as hostnames and reported 5.6% compliance. After I fixed the parsing, the next version flagged `127.0.0.1:8085`, my local dashboard, as out of scope.

I'd believed a compliance percentage from a parser that couldn't distinguish a command from a hostname. Testing it with a known allowed target and a known blocked target would have exposed the problem earlier.

One earlier engagement ran before I'd built the journal. I can review its evidence, but I can't reconstruct the missing execution events.

## How the recorded mistakes were caught

I kept a record over two days of the mistakes I found and how I caught them.

![Bar chart of eleven mistakes: 7 caught by mechanical checks, 2 by the other agent disagreeing, 2 by a human asking again, 0 by an agent correcting itself.](/assets/images/2026-12-09-How-can-agents-communicate-to-hack-a-target/fig5-how-caught.png)

*Figure 5. How eleven observed mistakes were caught.*

In these eleven cases, none of the agents caught its own mistake without another check. It's a two-day sample, not a general error rate.

Now I ask for the source, the command and output, and the run ID. I look for missing events and check the verifier against a known failure and a known control before trusting its numbers.

## What remains to be tested

I haven't run a controlled single-agent versus two-agent comparison on the same seven-machine lab with equivalent starting conditions and complete records of human intervention. The notes in this article don't establish whether the domain controller was compromised, nor how much time, if any, running two agents saved.

I haven't run a complete engagement through the journal from initial access to final reporting either. That's the next test. I want every reported finding linked to the command, target response, scope decision and evidence used to validate it.

---

*Also published on [m19o.github.io](https://m19o.github.io/posts/How-can-agents-communicate-to-hack-a-target/).*
