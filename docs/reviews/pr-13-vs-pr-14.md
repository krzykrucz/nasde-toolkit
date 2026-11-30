# PR #13 vs PR #14: two implementations of the Cursor support plan

| | #13 | #14 |
|---|---|---|
| Author | krzykrucz | adamKasapakis |
| Branch | `cursor/cursor-support-a442` → `cursor/plan` | `cursor/cursor-support-impl-6452` → `cursor/cursor-support-a442` |
| Size (vs its base) | +1288 / −86, 39 files | +1299 / −64, 35 files |
| Commits on common base | 13 | 15 |
| Scope | Plan Tasks 1–8, plus its own "Task 10" (`*` marker for Harbor-estimated costs), ADR/spec rewritten to say PENDING, ADR §9 "Deliberately unchanged" | Plan Tasks 1–8, plus 4 code fixes from its own final review; ADR/spec/plan untouched |
| pytest (run locally) | 517 passed | 519 passed |

## TL;DR

These are not stacked PRs. They are two independent runs of
`docs/superpowers/plans/2026-11-23-cursor-support.md` from the same base commit
`853b42e` (plan + commit-hook fix). #14's GitHub base is #13's branch only
because #13 held just the hook fix when #14 was opened.

About 95% of the code is identical: `configurable_cursor.py`,
`cursor_subprocess.py`, pricing rows, the token fix, examples and scripts.
The full #13 → #14 diff is +301 / −268 across 26 files, mostly docs.

- **#14's code is better.** It fixes a real judge bug that #13 has, attaches
  per-step usage the way Harbor does, cleans up the temp dir on failure and
  escapes Rich markup. Each fix has a test.
- **#13's docs are better.** They are honest about unverified e2e behavior; #14
  keeps text claiming a marker check "confirms" rule loading and a prompt-prefix
  fallback, neither of which exists. #13 also has more complete docstrings and
  troubleshooting.
- **Two design disagreements:** the judge-model stamp (`cursor/` prefix) and the
  `*` cost marker.

**Suggestion:** merge #14's code, then port #13's ADR/spec wording, docstrings
and (optionally) the `*` marker.

## Scorecard

| Topic | #13 | #14 | Verdict |
|---|---|---|---|
| Judge prompt location when only `mcp_config` / `append_system_prompt` is set | Passes a path only if `skills_dir` is set; otherwise the prompt says "current working directory", which is the empty temp cwd. **Bug.** | Always passes `workspace_path` | #14 |
| Per-step usage → step mapping (Opik spans) | `setdefault`: usage on the **first** assistant step of a model call | Overwrite: **last** step, matching Harbor, where tool calls go. Tested. | #14 |
| Temp dir leak when staging fails (e.g. missing `mcp.json`) | Leaks `nasde_eval_*` | `try/except BaseException: rmtree; raise`, tested | #14 |
| Rich markup in the fallback warning | Raw `{model!r}` | `escape(...)` | #14 |
| Judge model stamp (`evaluator_model`) | Raw model; rejected on purpose in ADR §9 ("judge moving to Harbor"), with docs saying "don't mix backends" | `cursor/<model>` when `backend = "cursor"`, so Claude and Cursor judge scores never average together (6 lines) | Design call, leaning #14 |
| `*` marker for Harbor-estimated cost in the `nasde run` table | Yes, plus footnote and 3 tests (added beyond the plan) | No; provenance only in `cost_source` | Scope call |
| ADR-015 / spec honesty | Marks rule loading, CLI flags and native skill discovery as PENDING; says there is no prompt-prefix fallback | Keeps the plan text: "An e2e marker check **confirms**… if not, the text goes at the start of the judge prompt". The check was never run and no fallback exists. | #13 |
| Docstrings mentioning Cursor (`plugin_registration`, `runner`, `token_metrics`) | Updated consistently | Not updated; `_refresh_agent_skills` contradicts itself ("Codex/Gemini/Cursor", then lists only `agents_skills/` and `gemini_skills/`) | #13 |
| `export_cursor_api_key.*` location | Only `scripts/`; skill docs say "not in `<SKILL_SCRIPTS>`, run from a checkout" | Both `scripts/` and `.claude/skills/nasde-benchmark-runner/scripts/`, like every other export script | #14 |
| User-facing docs | README pricing override example, troubleshooting section, effort guidance, OS table | Shorter; CHANGELOG keeps the `[#NN]` placeholder | #13 |
| Plan file | Appends "Task 10", after an earlier review comment on #13 asked to revert all changes to this file | Untouched | #14 |
| Host `.cursor/hooks.json` risk (judge runs with `--trust` in the agent-written workspace) | Present, not mentioned | Present, flagged in the PR body | Shared risk |

## Code differences

Diffs below are #13 → #14: `-` lines are #13, `+` lines are #14.

### `src/nasde_toolkit/evaluator.py`: #13 bug

The Cursor backend switches to a temp cwd when any of `skills_dir`,
`mcp_config` or `append_system_prompt` is set. #13 names the workspace only
when `skills_dir` is set, so a judge with only a system prompt is told to
analyze its own empty cwd. The workspace is reachable through `--add-dir`, but
the prompt never points there, which gives wrong scores without any error. #14
always names the path, which is harmless for Claude and Codex.

```diff
-    artifacts_dir = str(workspace_path) if eval_config.skills_dir else None
+    artifacts_dir = str(workspace_path)
```

In #13, the prompt builder falls back to:

```python
location_hint = (
    f"Analyze the artifacts in `{artifacts_dir}`."
    if artifacts_dir
    else "Analyze the artifacts in the current working directory."
)
```

The second change is the judge-model stamp (design call):

```diff
-    evaluation.evaluator_model = eval_config.model
+    evaluation.evaluator_model = _judge_model_label(eval_config)
...
+def _judge_model_label(eval_config: EvaluationConfig) -> str:
+    if eval_config.backend == "cursor" and not eval_config.model.startswith("cursor/"):
+        return f"cursor/{eval_config.model}"
+    return eval_config.model
```

### `src/nasde_toolkit/agents/configurable_cursor.py`: step attribution

Harbor's `CursorCli._convert_events_to_trajectory` does
`call_id_map[event.model_call_id] = step` on every assistant message, so tool
calls attach to the **last** step of a model call. #13's `setdefault` puts
token and cost metrics on the first step instead. Totals are unchanged; only
Opik's per-span attribution is off. #14 adds
`test_usage_lands_on_last_assistant_step_of_a_shared_model_call`.

```diff
         if event.model_call_id is not None:
-            self._model_call_step_ids.setdefault(event.model_call_id, step_id)
+            self._model_call_step_ids[event.model_call_id] = step_id
         return super()._build_agent_step(event, step_id, thinking)
```

Checked against the cached Harbor 0.19 source; the lock file pins 0.24.

### `src/nasde_toolkit/evaluator_backends/cursor_subprocess.py`: temp dir cleanup

If staging throws (e.g. a missing `mcp_config` file), #14 removes the temp
dir before re-raising. The rest of the file is byte-identical.

```diff
-        _stage_skills(eval_config, project_root, cursor_dir)
-        if _stage_mcp_config(eval_config, project_root, cursor_dir):
-            cmd.append("--approve-mcps")
-        _stage_system_prompt_rule(eval_config, cursor_dir)
+        try:
+            _stage_skills(eval_config, project_root, cursor_dir)
+            if _stage_mcp_config(eval_config, project_root, cursor_dir):
+                cmd.append("--approve-mcps")
+            _stage_system_prompt_rule(eval_config, cursor_dir)
+        except BaseException:
+            shutil.rmtree(temp_dir, ignore_errors=True)
+            raise
```

### `src/nasde_toolkit/token_metrics.py`: markup escaping

```diff
-    fallback_note = f"using Harbor estimate ({cost_source})" if cost_source else "cost left unset"
+    outcome = f"using Harbor estimate ({escape(cost_source)})" if cost_source else "cost left unset"
     console.print(
-        f"  [yellow]No pricing for model {model!r} in pricing.toml — "
-        f"{fallback_note}. "
+        f"  [yellow]No pricing for model {escape(repr(model))} in pricing.toml — {outcome}. "
```

#13 has the more accurate module docstring ("Claude, Codex and Cursor").

### `src/nasde_toolkit/runner.py`: #13's `*` marker

#13 adds a `harbor_estimated` flag per economics row (set when any trial's
`cost_source` starts with `harbor:`), appends `*` to the cost cell, and prints
a footnote:

```python
def _print_harbor_estimate_note(rows: list[dict]) -> None:
    if not any(row["harbor_estimated"] for row in rows):
        return
    console.print(
        "[dim]* Cost is Harbor's estimate (model not in pricing.toml); "
        "add it to pricing.toml for catalog pricing. Per-trial source: cost_source.[/dim]"
    )
```

#13 also updates the runner's docstrings to mention Cursor; #14 doesn't.
Auth and skills wiring are identical.

### Docstring-only differences

`plugin_registration.py` and `runner.py`: #13 says "Codex/Gemini/Cursor" and
lists `~/.cursor/skills` / `cursor_skills/`; #14 leaves "Codex/Gemini".
`scaffold/__init__.py`: same content, formatted differently. No behavior change.

## Tests

| File | #13 only | #14 only |
|---|---|---|
| `tests/test_evaluator_backends.py` | | Staging-failure cleanup; `run_evaluation` uses a temp cwd and cleans it up when context is set; `run_evaluation` runs in the workspace with no context |
| `tests/test_configurable_cursor.py` | | Usage lands on the last assistant step of a shared model call |
| `tests/test_evaluator.py` | | `_judge_model_label` prefixing |
| `tests/test_runner_economics.py` | 3 tests for the `*` marker and footnote | |

Neither PR adds a regression test for the evaluator prompt location (the #13
bug). If #14 lands, a one-assert test that `_build_evaluator_prompt` names the
workspace when only `append_system_prompt` is set would lock in the fix.

## Docs differences

### ADR-015

In #14, ADR-015 still says (plan text):

> An e2e marker check confirms that headless `-p --mode ask` loads an
> always-apply rule from the temp cwd. If it does not, the text is put at the
> start of the judge prompt instead.

Neither is true: e2e was skipped (both PR bodies say so) and
`cursor_subprocess.py` has no fallback. #13 rewrites this as:

> PENDING: an e2e marker check that headless `-p --mode ask` loads an
> always-apply rule from the temp cwd has not been run. The real-CLI flag check
> (`--trust`, `--mode ask`, `--add-dir`, `--approve-mcps`) and native
> `~/.cursor/skills` discovery have not been run against a real cursor-agent
> either; they gate release, not merge. A prompt-prefix fallback […] is not
> implemented.

#13 also adds **§9 "Deliberately unchanged"**:

- *Model-name normalization:* a bare slug fails per trial in Harbor (same as
  Gemini); a wrong provider silently loses the catalog price.
- *Judge-model stamp:* kept raw because judge execution is moving to Harbor;
  "do not mix judge backends within one job". This conflicts with #14's
  `cursor/` stamp; only one of the two can stand.

### Design spec and plan

- Spec: same PENDING fix as the ADR, plus the `*` marker and a
  "Deliberately not done" section (#13).
- Plan: #13 appends a "Task 10: Post-review follow-ups" section. An earlier
  review comment on #13 asked to keep this file identical to `cursor/plan`.

### `nasde-benchmark-runner` SKILL.md

- #14 uses `source $SKILL_SCRIPTS/export_cursor_api_key.sh` because it ships
  the script inside the skill.
- #13 has more content (OS table, effort guidance, model and effort
  troubleshooting, cost guidance) but has to tell users to run the script from
  a nasde-toolkit checkout.

### README and CHANGELOG

- #13 adds a "Pricing overrides (e.g. Cursor Teams)" README example and links
  the CHANGELOG entry to #13 (mentioning the `*` marker).
- #14 leaves the `[#NN]` placeholder.

## Unresolved in both

- **Host code execution via the judge.** With no context options, both
  backends run `cursor-agent --trust` on the host, with cwd set to the
  agent-written workspace. If `cursor-agent` loads a project
  `.cursor/hooks.json` (or MCP config) there, a benchmarked agent could run
  code on the host. Only #14 calls this out. The simple fix is to always use a
  temp cwd plus `--add-dir`; #14's prompt fix already keeps scoring correct
  in that setup.
- **No real `cursor-agent` run in either.** Flags (`--trust`, `--mode ask`,
  `--add-dir`, `--approve-mcps`), rule loading, `~/.cursor/skills` discovery
  and the bare-slug `[effort=…]` check are all unverified. That gates release
  for whichever PR lands.

## Recommendation

1. **Land #14** as the code base: the evaluator prompt fix, Harbor-consistent
   step metrics, temp-dir cleanup, markup escaping, and script placement that
   matches the existing convention.
2. **Port from #13:** the ADR-015 / spec PENDING wording, the Cursor docstring
   updates, and the README / troubleshooting content.
3. **Decide:** keep the `*` Harbor-estimate marker (#13, ~25 lines + 3 tests)?
   Keep the `cursor/` judge stamp (#14), or document it as rejected (#13 ADR §9)?
4. **Before release:** resolve the hooks.json risk, run the skipped e2e steps,
   and replace `[#NN]`.
5. Close the other PR so the branches don't drift further.
