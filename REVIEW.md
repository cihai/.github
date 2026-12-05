# Organization `.github` review rules

Posture: `stable` (changes here affect community health defaults and shared
prose standards across the [cihai](https://github.com/cihai) organization).

[Posture](CONTRIBUTING.md#posture) defines `experimental`, `stable` and
`private`.

Review the complete change against `<base>`, including untracked files. Report
all findings in one pass and do not edit files unless asked. Automated review
tools read `REVIEW.md` from `<base>`, keep total Markdown links across
`REVIEW.md` and `@`-included files at `64` or fewer, and skip symbolic links.

## What to check on changes to `cihai/.github`

1. **Interoperability over package-local mechanics**: Verify rules here govern
   observable contracts, Unicode Unihan terminology, prose quality, AI
   disclosure, and cross-repository hygiene rather than prescribing
   repository-local module layouts or stating cross-package runtime dependencies
   that `pyproject.toml` does not declare.
2. **Absolute URLs in inherited templates**: Verify `CONTRIBUTING.md` and
   `PULL_REQUEST_TEMPLATE.md` use full
   `https://github.com/cihai/.github/blob/HEAD/...` links so child repositories
   never render broken relative links.
3. **Shared policy parity**: Keep shared policy sections aligned with
   [libtmux/.github](https://github.com/libtmux/.github) where both
   organizations enforce the same rule, adapting only organization URLs and
   Unihan domain scope.
4. **Changing the map**: Do not `BLOCK` against `<base>:REVIEW.md` or
   `<base>:AGENTS.md` when a pull request migrates a shared rule cleanly to a
   single owner, updates references in the same diff, and states the old and
   new owner in the pull request body.

## Decision

Before blocking on placement, state the strongest case that the change is a
valid organization default or single-PR ownership transfer, and explain why
that case fails. Emit `BLOCK` or `NO FINDINGS` (plus optional non-blocking
`NOTE` items) without finding count or severity quotas. Every `BLOCK` must cite
the file and violated rule or failing input, and state a concrete command, URL
check, or source observation that would prove the finding wrong.

## Verdict

These rules decide which findings block.

- **Base run**: A finding that code misbehaves shows its check run on `<base>`
  and on the change, with one line of output from each.
- **Existing and separate**: Behavior `<base>` already has does not block.
  Report it as a `NOTE`, unless the change adds a promise the behavior breaks;
  then the broken promise is the finding.
- **Unverified**: A gate nobody ran is unverified. Name the command that would
  run it. It holds the merge until someone runs it, and it does not make the
  verdict `BLOCK`.
- **Behavior defects**: A behavior defect blocks when a caller can reach it in
  a supported environment, or when it breaks a promise in the pull request
  description, a docstring, help text or the changelog. Otherwise it is a
  `NOTE`.
- **Checks and claims**: A weakened check, a rule written in a second place and
  a behavior claimed as tested with no test that bites block whether or not a
  caller reaches them.
