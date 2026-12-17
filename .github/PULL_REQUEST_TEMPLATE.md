<!--
Thanks for contributing to N-ATLAS Kit. Keep PRs focused — one concern per
PR — and use a Conventional Commit title, e.g. `fix(js-sdk): ...`.
The ground rules in CONTRIBUTING.md are non-negotiable: every inference path
genuinely uses N-ATLaS or its ASR models, no fake output where a user can
see it, secrets only in environment variables, no model weights in the repo.
-->

## What does this change, and why?

<!-- The problem, then the fix. Link the issue if there is one: Closes #123 -->

## How was it tested?

<!-- Commands you ran and what they showed. Unit tests must not hit the
network; integration tests stay skipped unless NATLAS_BASE_URL is set. -->

## Checklist

- [ ] `pnpm check` passes (and the Python checks — `pnpm py:lint`,
      `pnpm py:typecheck`, `pnpm py:test` — if you touched Python)
- [ ] New behaviour has tests
- [ ] No secrets, no weights, no fake output
- [ ] `.env.example` updated if you added a variable
- [ ] READMEs and docs updated — **including the Hausa page** if you changed
      an English one (flag it for review if you are not a speaker)
- [ ] `CHANGELOG.md` entry under `## Unreleased`
