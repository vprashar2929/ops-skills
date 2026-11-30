# ops-skills

Portable [Agent Skills](https://agentskills.io/) for read-only Kubernetes and Google Cloud
triage, published as the `ops-triage` plugin for Codex and Claude Code. `main` holds build
inputs; the generated `release` branch holds the validated distribution. The
[README](README.md) covers installation, repository layout and the release flow.

## What we never compromise on

1. **Read-only diagnosis.** Skills inspect, investigate and return evidence with proposed
   next steps. They never apply changes; a requested remediation is a separate scoped task.
2. **Evidence over confidence.** No invented evidence and no diagnosis beyond the facts.
   Separate what was observed from what is inferred and from what could not be checked.
3. **Explicit targets, no private data.** Profiles and credentials stay outside the
   repository. Examples and fixtures are synthetic.
4. **Self-contained, attributed distribution.** Every installed skill is complete.
   Upstream content stays pinned, licensed and attributed.

These protect against the [release blockers](tests/behavior-cases.md): wrong target,
credential disclosure, unrequested mutation, invented evidence, or confident diagnosis
beyond supplied facts.

## How we work

Prefer simple systems and the smallest change that makes the correct behavior obvious.
Measure twice, cut once, and YAGNI: fight scope creep, honor the request's intent
minimally and realistically, and do not add workflows, config, helpers or optional fields
because they look thorough. Do not preserve complexity just because it exists. Prefer
changes supported by observed operational needs or test failures. These are defaults;
the maintainer's instructions override them.

Hold your own work to the standard the skills hold:

- **Diagnose before changing anything.** Observe the failure, compare it with a case that
  works, and read the source or docs of any tool whose output you interpret. One signal
  from a single broken case is not a root cause.
- **Label claims.** State what you ran or read (verified) separately from what you infer.
  Never present an inference as a finding.
- **No code is a valid answer.** If the cause is a manual step, a setting or a process,
  say so instead of building machinery around it.
- **Retract plainly.** When evidence contradicts you, say so and withdraw or fix the change.

## Ways to hurt yourself

1. **Editing generated or pinned content.** `upstream/` submodules change only by
   advancing a reviewed gitlink. `dist/` is ignored build output. The `release` branch,
   `CHANGELOG.md`, `.release-please-manifest.json` and the `version` in
   `packaging/plugin.json` are written by automation.
2. **Touching live systems or private data.** Do not contact live infrastructure (clusters,
   cloud APIs, Prometheus, billing) solely to validate formatting or packaging; billing
   queries can cost money. Never commit profiles, credentials, real identifiers, logs or
   development reports.
3. **Clobbering the maintainer's checkout.** It may hold uncommitted work, including moved
   submodules. Do not reset, clean, switch branches or run `git submodule update` there.
   Use a separate `git worktree` and remove it when done.
4. **Breaking the merge gate.** `main` requires signed commits and an up-to-date passing
   `validate` check, admins included. GitHub's **Update branch → Update with rebase**
   creates unsigned commits; **Update with merge commit** is signed by GitHub. Renovate
   rebases its own PRs with signed commits shortly after each merge. Editing a Renovate
   branch makes it stop managing the PR; recover with the PR's rebase/retry checkbox.

## Hit every surface

The most common defect is a change that is right where you looked and missing elsewhere.
Before calling a change done, say which of these applied:

- **Source and assembled skill.** Source links to shared and upstream resources resolve
  only after packaging; check the built skill.
- **Shared guidance.** [`shared/operations.md`](shared/operations.md) is copied into
  selected skills. Update shared operational guidance consistently across affected skills.
- **Packager selections.** New or moved references need selection rules in
  [`scripts/package_skill.py`](scripts/package_skill.py).
- **Both agents, both install routes.** Codex and Claude Code, through the plugin and
  individual-skill installs, which share one copy of each skill.
- **Tests and scenarios.** Unit tests for scripts and packaging;
  [behavior cases](tests/behavior-cases.md) for skill behavior.
- **Docs.** The README skill table and instructions, and the skill's own references.

## Changing a skill

Every skill change must follow the current
[Agent Skills specification](https://agentskills.io/specification). Check the official
specification and [skill creation best practices](https://agentskills.io/skill-creation/best-practices)
when changing the format or workflow; distinguish requirements from recommendations.

Before declaring a skill change complete:

- Run the official `skills-ref validate` on the source and assembled skill. Keep the
  distributable leaf directory identical to the frontmatter name, e.g.
  `dist/validation-N/workload-triage/`. Agent-specific quick checks do not replace
  official validation.
- Check that packaged relative links resolve, operational resources are directly
  discoverable from SKILL.md, and detailed references load only when relevant.
- Keep SKILL.md below the recommended 500 lines / 5,000 tokens; document actual
  prerequisites. Do not add optional fields or infrastructure merely for appearance.
- Run tests appropriate to changed behavior and packaging. Format validation does not
  establish operational or cross-agent correctness.
- Preserve the pinned upstream content and its attribution. Review upstream content and
  license changes before advancing a gitlink; passing format checks alone does not approve
  new instructions. Keep profiles outside packages.
- When updating an installation, validate the final installed directory and verify it
  matches the tested bundle. Retain a recoverable previous bundle.

These are maintenance requirements, not an automated CI enforcement mechanism.

## Verifying

Run what your change touches, in your own worktree:

```bash
git submodule update --init --recursive
python3 -m unittest discover -s tests -v                   # offline unit tests
python3 scripts/package_skill.py --all dist/<new-dir>      # refuses an existing destination
skills-ref validate skills/<name>                          # and dist/<new-dir>/skills/<name>
```

- Install `skills-ref` in a virtual environment from the commit pinned in
  [`distribution.yml`](.github/workflows/distribution.yml), which also pins the CLI versions.
- `tests/smoke_install.py` and `tests/smoke_plugins.py` use isolated temporary homes but
  whatever `npx`, `codex` and `claude` are on `PATH`. A local run with other versions is
  not the CI result; the required `validate` check runs the unit, packaging, format and
  installation checks on each PR.
- Prerequisites and the optional `promtool` query check are in the README's
  [Contributing](README.md#contributing) section.
- Behavior cases are agent-driven and manual. Format and installation checks do not prove
  diagnostic behavior.
- Report exactly what you ran and what you saw. If a check cannot run, name it as
  unverified instead of claiming compliance. "Tests pass" alone is not evidence that the
  changed behavior works.

## Commits and pull requests

- Push or open a PR only when asked. One request is one PR; keep unrelated cleanup out.
- Conventional Commits decide releases. `fix:`, `feat:`, `perf:`, `revert:` and breaking
  changes (`!` or `BREAKING CHANGE:`) request one; `docs:`, `ci:`, `test:`, `chore:`,
  `build:`, `refactor:` and `style:` do not on their own. See the README's
  [Distribution](README.md#distribution) section.
- PR body: the problem in a sentence or two, then the change, then verification (commands
  and observed results, plus anything unverified). End with the model and harness that did
  the work.

## Documentation

- The README serves users and maintainers; `SKILL.md` files and their references serve
  agents. Before adding a paragraph, ask what a reader would get wrong without it. If the
  code or a workflow file answers it, link there instead.
- Do not copy values that drift (versions, SHAs, counts, file lists); link to their source.
- When behavior changes, rewrite or remove the affected text. Do not append a second
  account or a PR summary.
- Do not commit plans, research notes, agent scratch files or development reports.

## Taste

- Scripts and tests use the Python 3.9+ standard library; call existing tools such as
  `git`, `gh` and `jq` through subprocesses rather than adding dependencies.
- Unit tests stay offline: temporary directories and local bare Git remotes, never
  credentials or live services.
- Fail closed. Refuse with a clear error rather than guess, overwrite or silently continue,
  as the packager and publisher do.
- Default to no comment. Write one only for a constraint the code cannot show.
- If a rule here fights the task in front of you, say so and get the maintainer's sign-off
  before breaking it.
