---
name: ship
description: "Ship the feature grilled or planned in this conversation — unattended, independent slices side by side in their own worktrees, landing on the default branch."
disable-model-invocation: true
---

# Ship

Read [`leading`](../leading/SKILL.md) before anything else and follow it; this file holds only the technical shipping steps. Invoking `/ship` is the EM leaving the room — the run is unattended.

`/implement` is user-invocable: read `~/.claude/skills/implement/SKILL.md` and follow it. Install it from [mattpocock/skills](https://github.com/mattpocock/skills).

## 1. Cut the slices

The feature is the one grilled or planned in **this conversation**. Read [`SLICING.md`](SLICING.md) and cut its **vertical slices** from the conversation by it. Nothing in context to ship — say so in one line and stop.

**Prototype first.** If any slice changes what the user sees, this conversation must include a prototype the user has reacted to: a `/prototype` run, or a link to one. If it has none, stop before making a worktree and say only: "This changes the UI and has no prototype. Run `/prototype` first, or `/ship no prototype` to go without one." Skip this check when the `/ship` arguments say no prototype is needed, in any wording.

Then claim the feature's **worktree** — one branch, one tree:

```
git worktree add <worktree-root>/<repo>-<slug> -b ship/<slug>
```

The **worktree root** — read from `CLAUDE.md`, else `../.worktrees/` beside the repo — sits outside every repo. Undeclared, use that fallback and record it in `CLAUDE.md` as part of the run. `<slug>` names the feature; that path is the working root for you and every subagent.

Scratch files — stubs, logs, screenshots, throwaway scripts — live in `.scratch/` inside the worktree, so removing the worktree removes them. List `.scratch/` in the repo's `info/exclude` if it is not there yet; `git rev-parse --git-common-dir` finds it, and every worktree shares it.

Announce the `Sizing:` line, then a table of the ordered slices — one row each — and start. `Plan` is five words at most, plain English; `Depends on` gives slice numbers or `—`. Add a `Repos` column only when the run touches more than one repo. `Status` is one emoji: ⬜ not started · 🔨 building (a worker holds it) · 🔍 validating · 📦 built, QA pending · ✅ landed on the branch · ⛔ blocked or parked. The `Landing:` line under the table tracks the branch: ⬜, then `🔀 landing`, then `✅ landed`. Re-post the table whenever a slice changes status.

```
| # | Status | Plan                        | Model  | Depends on |
|---|--------|-----------------------------|--------|------------|
| 1 | ✅     | Store lookups in cache      | sonnet | —          |
| 2 | 🔨     | Show cached result on card  | opus   | 1          |

Landing: ⬜
```

## 2. Run the slices

Start every slice whose dependencies are done, all in one message, up to the **cap**: 3 at once, or the lower number the repo's `CLAUDE.md` or skill sets. The cap protects the machine's memory, CPU and disk. When a slice finishes, start the next ready one. Two ready slices that change the same files still run one after the other.

When slices run side by side, each gets its own worktree, branched from `ship/<slug>` at `<worktree-root>/<repo>-<slug>-<n>`. When it is green, rebase it onto `ship/<slug>`, fast-forward `ship/<slug>` to it, then remove its worktree and branch. A lone slice works in the main worktree as before.

A worker that reports running out of context or being compacted held a slice too big for one window: split that slice in two and dispatch each half fresh. Each slice's brief adds to leading's: "Implement this slice with `/implement`. Land it **green**, then commit to the current branch. If you cannot go green, report why instead of committing. Put scratch files in the worktree's `.scratch/`, and list anything you left outside it."

An emulator, a device, a fixed port are **exclusive**: a slice holds one until it lands; a UI worktree takes its own port. Other sessions share them too — the repo's `CLAUDE.md`, or a skill it points to, names each one and how to lock it. When one is busy, the slice still builds, runs every check that does not need it, and reports the QA still pending. Hold that slice as **built, QA pending**, and once the resource frees, dispatch just the QA. QA is done only when it passes on that resource.

**Validate** every return — what reaches the EM must work as specified:

- run green in the worktree yourself
- check the diff against the acceptance criteria, and that tests exercise the behaviour rather than restate it — brief a subagent for this and take back a thin verdict; read the diff yourself only for taste work
- when a slice is meant to keep behaviour the same (a refactor), compare old and new directly: change one input at a time and check both react the same way. A test that captures a single moment, such as a screenshot or one call, cannot show this.
- exercise every door the change reaches, in the host it runs in — not just the screen the slice was about. List the entry points that execute the changed code and use each once, the cheapest way that proves it, as the repo's `CLAUDE.md` or skill describes: other processes, other apps' hosts, boundary data (empty, one-screen, first run). A shared helper changed is every caller changed.

## 3. Land

When the last slice is green, **land** the branch — re-post the table with `Landing: 🔀 landing`, then `✅ landed` once the fast-forward lands:

1. Rebase `ship/<slug>` onto the **default branch** **inside the worktree** — never merge; history stays linear. It moved while you worked, so expect real conflicts; they are yours to resolve here, where a bad rebase costs nothing. Never `git merge` the default branch into any branch, a slice's included. To catch up, rebase.
2. Verify green again.
3. Land on the default branch as a strict fast-forward. Rejection means it moved again: re-rebase, verify green, retry.
4. Remove the worktree and delete the merged `ship/<slug>` branch.
5. Bounce whatever runs the code — restart the server, reinstall the app — so the EM can watch it live. The repo tells you how.
6. **Clean up** everything the feature opened, whether you or a subagent started it:
   - worktrees and branches already merged into the default branch — `git worktree list`, `git branch --merged`; prototype or scratch worktrees whose verdict has been folded in go too
   - dev and test servers, stubs, and prototype servers — stop them and confirm their ports no longer answer
   - emulators booted for QA — shut them down (`adb -s <serial> emu kill`) unless another session holds them
   - scratch databases and temp files left outside the worktree, which every slice's report lists

   Leave nothing running that the EM did not ask to keep. Anything you could not stop, or chose to keep, goes in the final report with the reason.

A blocked run leaves its worktree standing, and the servers and emulators that its QA still needs. Everything else is cleaned up.

In the final report, "what stands between here and prod" names migrations, config, rollout order, and anything unverified. A "cleaned up" line lists what was torn down and anything left running.
