---
name: plan-review
description: Use only on explicit request, before a build — "review the plan", "get a second opinion on this plan", "verify the plan with two models". One round of two independent reviewers (Codex plus one Claude) that report only what would ship wrong, then one fix pass on the plan. Never loops, never writes code.
disable-model-invocation: true
argument-hint: "[plan path] [repo root]"
---

# Plan Review — one round, two reviewers, blocking findings only

Two reviewers from different model families read the plan and the real code, each on its
own. You check their findings against the code, fix the plan once, and stop.

**Done:** every finding is applied to the plan or rejected with a one-line reason, and the
user has a short report.

**Never:** run a second round, re-review your own fixes, or change code. Past reviews show
round 1 holds almost all the findings that matter; later rounds mostly find problems created
by the previous round's fixes. If the user wants another round, they run this skill again.

## Arguments

- Plan path (optional). Without one, use the plan file this conversation last wrote or
  read. If there is none, ask for the path.
- Repo root (optional). Default: the directory that holds the code the plan changes. A
  parent folder holding several repos is fine.

## Reviewers

- **Sol:** Codex CLI, `gpt-6.2-sol`, high effort, read-only sandbox. Always a fresh
  `codex exec` process, also when you are Codex yourself.
- **Claude:** if you are Fable (your model id contains `fable`), the reviewer is `opus`.
  On any other model, Codex models included, it is `fable`.

Neither reviewer sees the other's output or this conversation. Give both the same prompt.
If the `codex` or `claude` CLI a reviewer needs is not installed, run the other reviewer
alone and say so in the report.

## Steps

1. **Write the prompt to a file** (`mktemp "${TMPDIR:-/tmp}/plan-review-prompt.XXXXXX"`),
   filling in the plan path and repo root:

   ```text
   Review the implementation plan at <plan path> against the real code under <repo root>.
   Read the plan in full, then read the code it refers to. Do not edit anything.

   Report ONLY findings where a competent engineer who follows the plan exactly would
   ship something wrong:
   - wrong behaviour a user hits in normal, everyday use;
   - lost, corrupted or leaked data, or a security or privacy hole;
   - a claim the plan makes about existing code that is false (cite file:line);
   - a step that cannot work as written (missing wiring, wrong order, an API that does
     not exist).

   Do NOT report: wording, structure, missing detail an implementer would settle, extra
   tests, rare races or crash-at-one-instant paths, style, naming, or alternative designs
   that are merely nicer. If you are unsure a finding meets the bar, leave it out.

   Output exactly:
   VERDICT: SHIP | FIX-FIRST
   FINDINGS:
   - [plan section] What would go wrong, in one or two sentences. Evidence: file:line.
     Smallest fix: one sentence.
   An empty FINDINGS list with VERDICT: SHIP is a good answer.
   ```

2. **Start both reviewers at the same time.**
   - Claude, when you are Claude Code: `Agent` with `subagent_type: general-purpose`, the
     model from Reviewers, and the prompt file's text as the whole prompt. It runs in the
     background.
   - Claude, when you are Codex or any host without that tool: a second shell command with
     a 15-minute limit, started alongside Sol's. The tool list keeps it read-only:

     ```bash
     out=$(mktemp "${TMPDIR:-/tmp}/plan-review-claude.XXXXXX") && cd "<repo root>" && claude -p --model fable --tools 'Read,Grep,Glob' --strict-mcp-config --mcp-config '{"mcpServers":{}}' --settings '{"disableAllHooks":true}' --disable-slash-commands < "<prompt file>" > "$out" 2> /dev/null; echo "exit $? out $out"; cat "$out"
     ```

   - Sol: one foreground shell command with a 10-minute limit (`timeout: 600000` in
     Claude Code):

     ```bash
     out=$(mktemp "${TMPDIR:-/tmp}/plan-review-sol.XXXXXX") && cd "<repo root>" && codex exec -s read-only --skip-git-repo-check --ignore-user-config -c features.hooks=false -c features.plugin_hooks=false -c features.plugins=false -m gpt-6.2-sol -c model_reasoning_effort=high -o "$out" "$(cat "<prompt file>")" < /dev/null > /dev/null 2>&1; echo "exit $? out $out"; cat "$out"
     ```

   Tell the user both are running and that it usually takes 10 to 15 minutes.

3. **Wait for both.** If one fails or times out, continue with the other and say so in the
   report. If Codex fails on auth, billing or quota, say that too; do not retry.

4. **Check every finding against the code yourself** before accepting it. Open the cited
   file and line. Accept a finding only when it is true and meets the bar in the prompt.
   Reject the rest with one line each. A finding both reviewers raised still gets checked.

5. **Fix the plan once.** Make the smallest edit that removes each accepted finding. Do not
   add scope, new phases or new safeguards the finding did not ask for. If a fix needs a
   product decision, do not guess: leave the plan text alone and list the question for the
   user.

6. **Report in the chat**, short:
   - each reviewer's verdict;
   - accepted findings, one line each, tagged `[Sol]`, `[Opus]` or `[Fable]`, or `[Both]`,
     with what changed in the plan;
   - rejected findings with the one-line reason;
   - questions that need the user;
   - the plan path, and one line saying the fixes were not re-reviewed.

   Delete the prompt and output temp files. Do not start the build; the user decides what
   comes next.
