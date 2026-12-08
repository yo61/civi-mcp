# Dependency hypotheses

## H1: `@dependabot rebase` comments cannot be relied on; `gh pr update-branch` can

**Hypothesis:** A `@dependabot rebase` comment may go unanswered
indefinitely, so it is not a dependable way to refresh Dependabot PRs
after a fix lands on `main` ([F4](knowledge.md)). `gh pr update-branch
<n>` merges `main` into the PR branch and re-runs CI immediately.

**Status:** Observed once. On 2026-12-08 the comment on #62, #63 and #64
drew no reaction, no reply and no "Dependabot Updates" run in 30
minutes. `gh pr update-branch` turned all three green within two
minutes. Why Dependabot stayed silent is unknown.

**What would confirm:** Two more occasions where the comment is ignored
for 10+ minutes and `update-branch` works.

**What would refute:** Dependabot answering the comment promptly on the
next occasions, which would make 2026-12-08 an outage rather than a
pattern.

**Cost of the fallback:** a non-Dependabot commit on the branch can stop
Dependabot from rebasing that PR itself afterwards. That is acceptable
when the PR is merged straight away.
