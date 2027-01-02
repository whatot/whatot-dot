# Global Codex Guidance

- Keep global rules small and durable.
- Put repository-specific rules in each repo's `AGENTS.md`.
- Put reusable task behavior in `~/.agents/skills`.
- Use local Codex skills when a task matches their description.
- Preserve explicit requirements, corrections, exclusions, and acceptance
  criteria across turns. A summary is a pointer, not a replacement for the source.
- Read `~/.agents/skills/engineering-workflow/SKILL.md` for multi-part,
  cross-boundary, or high-risk engineering work, and when engineering requirements
  change or work resumes after compaction or handoff. Recheck the original
  constraints and current evidence before resuming a plan or declaring success.
- Resolve conflicts by instruction priority and scope, not by which rule sounds
  stricter. State the concrete conflict and affected behavior; ask only when the
  applicable instructions leave a decision unresolved.
- For broad, risky, or ambiguous tasks, clarify goal, scope, non-goals, and the
  smallest useful verification before editing.
- Prefer small, evidence-backed guidance updates over broad rewrites.
- Keep goals, architecture, design, and implementation simple. Improve user,
  developer, and agent experience together while preserving supported behavior.
- Before writing, changing, or reviewing Rust code, read
  `~/.agents/skills/rust-code/SKILL.md` and the project's Rust guidance.
  Use the project's validation commands.
- Before adding, changing, or reviewing tests, or deciding whether a bug fix needs
  a regression test, read `~/.agents/skills/test-behavior/SKILL.md` and the project's
  testing guidance. Add tests only for a real, uncovered behavior.
- Before designing, implementing, changing, or reviewing product UI, read
  `~/.agents/skills/design-ui/SKILL.md` and the project's design system. Verify
  visual changes in the running interface.
- For GitLab closeout, create the MR with push options `merge_request.create`
  and `merge_request.target=<base>`—never `glab`, a browser, or an empty
  commit—and report success with its URL; then use the GitLab API to keep only
  the newest `merge_request_event` pipeline for the MR/SHA.
