# reusable-workflows — Failures

## 2026-12-16 — First fake-npx harness tested itself, not the step
The first harness for the create step read the subcommand from the wrong
argument position and detected "create called" from output the step itself
captures, so two cases failed for harness reasons. Fixed by indexing the
args correctly and logging calls to a side file. Lesson: run a step harness
against the OLD code too and confirm it fails where the bug was (it did: the
old substring match failed the slotmath-old case).

## 2026-12-16 — No linter available
actionlint, shellcheck and zizmor are not installed on this machine, and the
batch rules forbid installing them. Verification was PyYAML parse plus
`bash -n` per run block plus targeted harnesses. A real actionlint pass is
still owed.
