# AGENTS.md

This file defines repository-local working rules for human and AI contributors.

## Project Names

- The Rust project, repository, workspace, and command-line binary are named
  `epithema`.
- The sister R package and repository are named `epithemaR`.
- Historical references to the upstream EMBOSS tool suite should remain
  `EMBOSS` when they describe legacy applications, source material, or method
  provenance rather than this project's own brand.

## Operating Rules

1. Keep changes scoped.
   - Any code or documentation modification must touch only the parts of the
     codebase that are essential to the intended change.
   - Do not refactor unrelated modules as part of an otherwise local fix or
     feature.

2. Maintain git hygiene through completion.
   - Before starting work, inspect `git status`.
   - After making modifications, ensure the working tree is understood and
     intentional.
   - Any prompt that results in code changes must end with those changes being
     reviewed, committed, and pushed before the task is considered complete.
   - Documentation-only changes should also be committed and pushed unless a
     user explicitly asks to keep them local.

3. Maintain documentation honestly and religiously.
   - Documentation is a first-class subsystem.
   - Do not imply validation, provenance, harvesting, comparison, or feature
     completeness that does not exist.
   - Generated pages, autodoc contracts, validation stubs, and release/readiness
     reports must describe the actual state of the codebase.

4. Keep code method-associated and legible.
   - Rust implementation files should prefer method-associated naming where a
     tool has method-specific logic.
   - When logic spans more than one method, split it into discrete, logically
     named files rather than growing unrelated shared modules.
   - Prefer explicit naming over broad catch-all modules.

5. Preserve governed architecture.
   - The governed tool registry is the source of truth for exposed methods.
   - Documentation, validation, release reporting, and bridge surfaces should
     derive from governed sources rather than hand-maintained parallel lists.

6. Prefer additive, low-risk progress.
   - Stabilization and sweep work should proceed in coherent families.
   - Avoid speculative redesigns unless a task explicitly calls for them.

7. Validate before close-out.
   - Run the smallest practical set of checks that demonstrates the change is
     correct.
   - If environment limits block a check, state that plainly rather than
     implying success.

## Kanon identity contract

- This repository's Mnemosyne product or component identity must be registered
  in the authoritative Kanon registry at
  `https://github.com/sagrudd/kanon`.
- Changes to the stable identifier, display name, repository location, crate,
  package, container, binary, product-manifest or schema coordinates, supported
  host modes, dependencies, compatibility, lifecycle, aliases, deprecation, or
  replacement must include the corresponding Kanon change in the same delivery
  transaction or an explicitly linked Kanon pull request.
- Before a release, verify that this repository's Kanon identity and dependency
  declarations match the release artefacts. Once Kanon channels and locksets
  are operational, releases and maintained product branches must use the
  applicable supported channel and pin the resolved lockset identifier and
  digest.
- Do not invent, rename, or reuse Mnemosyne product identifiers locally. Do not
  treat registration in Kanon as proof that a component is installed,
  entitled, healthy, or supported by every host profile.
- If live Kanon services are unavailable, use a verified pinned Kanon snapshot
  or lockset. Do not bypass identity or compatibility validation to make a
  release proceed.

## Shared release and change discipline

- Follow Semantic Versioning for every release-facing crate, package, binary,
  container, schema, manifest, API, and other independently versioned
  compatibility contract. Use `PATCH` for compatible fixes, `MINOR` for
  backwards-compatible capability, and `MAJOR` for incompatible change.
- A major version bump must not be implemented, tagged, or published without
  explicit approval from a human reviewer or the project owner.
- Every completed code change must be committed and pushed to the configured
  remote before the task is considered complete. Material documentation,
  schema, configuration, test, packaging, and operational-policy changes must
  be committed and pushed as well.
- Before committing, inspect status and diffs, stage only the intended paths,
  and preserve unrelated user or agent work. Never reset, overwrite, stash, or
  reformat unrelated changes merely to obtain a clean tree.
- Run the narrowest relevant formatting, lint, test, build, documentation, and
  compatibility checks before pushing. Do not knowingly push a failing change
  unless a human reviewer explicitly accepts the exception; report any check
  that could not be run.
- Update public documentation, contracts, compatibility or migration guidance,
  changelog/release notes, and version metadata together with the behavior they
  describe.
- Never commit secrets, credentials, private keys, production personal data,
  generated caches, or unreviewed large/binary artefacts. Preserve lockfiles,
  checksums, provenance, and dependency evidence required for reproducible
  releases.
- If commit, push, or required verification is blocked, report the precise
  blocker and any files or commits left outstanding rather than claiming the
  task is complete.
