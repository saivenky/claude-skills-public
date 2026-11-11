# Coding Research

Read this when a research item depends on code: how a repo is built, what it does, or which library to use. Tell each sub-agent what kind of answer the item needs.

- **Design**: ask for the code itself, not a summary. Have it copy the relevant interfaces, function signatures and the places they are called, cut down to the part in question.
- **Behaviour**: to learn whether something works, have a sub-agent run it rather than read it. Ask for a small throwaway test, or use the [`prototype`](../prototype/SKILL.md) skill, in its own worktree. It reports what the run printed.
- **Findings that overlap**: when two findings touch the same code, give the later sub-agent the earlier finding, or send one sub-agent to check them against each other.
- **Library and API facts**: send these through [`research`](../research/SKILL.md), so the answer comes from official sources and names the version.
