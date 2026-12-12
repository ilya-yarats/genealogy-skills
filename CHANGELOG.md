# Release notes

## 0.3.7 · Unreleased candidate · 2026-12-12

- Require two separately locatable accounts for `independent-support`
  in a v1 claim. Distinct excerpts at the same location do not count
  twice. Check how each account learned the fact before using that label.
- Separate a completed index query from the wider event question. Keep
  missing dates, roles or spellings visible before inferring absence.
- Compare canonical Unicode spellings separately from mixed-script,
  accent and transliteration variants. Retain original names and exact IDs.

## 0.3.6 · Unreleased candidate · 2026-12-12

- The researcher tracks supplemental inventories separately, keeps lettered
  file numbers, follows documented changes of reference and records where
  to resume after gaps. A title search covers only the fields searched.
- Three Ukrainian archive routes illustrate Soviet-era finding aids.
  The interview and evidence review skills and v1 handoff format are unchanged.

## 0.3.5 · Local candidate · 2026-12-12

- Separate namesakes even when two fields are blank. Preserve disputed dates
  and distinguish the date of a record from the date to which an age refers.
- Resume an interrupted search at the missing page. Check applied filters,
  actual months and renumbered files before drawing conclusions from absence.
- Preserve the speaker and qualifications on replay. Keep the written reading
  and the proposed correction distinct.
- The v1 wire format is unchanged. The validator now flags identical citations
  within a claim, evidence from unseen objects, and binary self-relationships.
  Keep earlier results intact and explain corrections in a separate proposal.
- Plugin metadata uses `public_base_commit` for the comparison point.
  The new files are identified by their own source commit and hashes.
  The preserved 0.3.3 and 0.3.4 evaluations describe those versions only.

## 0.3.4 — Reference validation, plugin packages and scoped native checks (prepared locally)

- Explicit person/source reference checks for documented immediate `claim.value`
  fields; documented binary kinship predicates require a second person.
- Clarified omitted relationship participants, with an explicit-possessive positive
  control. Unresolved mentions remain usable leads; no participant is invented.
- Removed the Cyrillic heuristic. Original spellings and quotations are preserved;
  privacy-pattern, file-set, checksum, symlink and link gates remain independent.
- Eight paired synthetic inputs, separate rubrics, first-response copies with declared path-only redactions and
  run metadata, plus the review's original known-failure output and provenance.
- Public reference/evidence regression tests and CI; editorial examples and prior
  evaluation outputs remain unchanged.
- OpenAI and Anthropic plugin archives built from the same unchanged three-skill
  runtime, with host-specific manifests, licenses, provenance and offline checks.
- Clean-source plugin build support: builder, verifier, pinned templates/schema
  and license, focused regressions and a standard-library offline check that
  builds both profiles twice, verifies the ZIPs/extractions and compares hashes.
  The existing CI matrix runs that check without installing or loading plugins.
- Isolated Codex CLI 0.166.0 native loading and three explicit calls completed;
  their first JSONs validate and independent content/scope assessment passes
  21/21 criteria. The interview loader's truncation warning and full-file recovery
  are disclosed in the compatibility notes.
- Claude Code 2.1.206 registers all three plugin skills; real model calls remain
  unverified after the test account's authentication/subscription blocker.
- Updated consumer instructions, compatibility limits and local 0.3.4 release
  preparation. Earlier archives, first responses and version notes are retained.

The schema stays `genealogy-handoff-1`. Invalid typed references and missing binary
participants previously tolerated by the validator now fail. Unknown predicates,
free text and arbitrary nested extension objects retain their existing semantics.
Do not invent a relative to make an old handoff pass. The runtime core is pinned
to public `f095c56`; delivery metadata identifies the later local packaging source.
This preparation does not publish a release, install the rebuilt archives or
repeat the earlier native calls. Automatic selection, GUI hosts, live archives
and a no-skill superiority comparison remain unverified.

## 0.3.3 — Public source and hosted CI

- Public source at `ilya-yarats/genealogy-skills`, integrated through reviewed
  PR #1. No tagged release was issued as part of that integration.
- A clean source export with pinned, read-only GitHub Actions checks for Linux,
  macOS and Windows; no publishing, installation or merge automation.
- Repository checks stage a temporary consumer package. The release ZIP keeps
  its exact manifest and excludes Git metadata and repository-only CI files.
- Regression coverage for source/export boundaries and self-contained checks.

All runtime instructions, contracts, six authored JSON examples and original
evaluation responses are unchanged. Previous archives are preserved. Local
verification is separate from hosted checks. PR #1 and its main commit passed
all three configured platforms; those checks establish package structure, not
agent installation or genealogical accuracy.

## 0.3.2 — Genealogy Skills family candidate

- A family README with task selection, common principles and explicit handoffs
  between the three independently usable skills.
- A complete synthetic interview -> research -> evidence-review walkthrough,
  with three cumulative JSON examples retaining IDs, original evidence, search
  provenance, unresolved identity and the owner's accepted value.
- Development and contribution rules covering new-skill proposals, shared
  contracts, preserved evaluations, versioning and release boundaries.
- Export and integrity checks include the new documentation and all six JSON
  examples. The previous 0.3.1 archive and all historical responses are preserved.

Runtime instructions, skill names, licenses, shared contracts and the handoff
validator are unchanged from 0.3.1. The schema remains `genealogy-handoff-1`.
The new workflow is authored teaching material, not a new model benchmark or
evidence of automatic orchestration. This is a local prepared candidate.

## 0.3.1 — English distribution candidate

- English entrypoints, shared references and Codex UI descriptions for all three
  skills. The existing task, access, provenance and proposal boundaries are retained.
- A collection README with installation, first-use prompts, requirements,
  troubleshooting and explicit compatibility limits.
- Three small English worked examples and an optional offline handoff validator.
- Corrected interview demonstrations: notebook compiler remains unknown, and the
  acquaintances' viewing medium is unspecified. Original test responses are unchanged.
- A deterministic, allowlisted ZIP with source revision and file checksums.
- Explicit coverage-target guidance matching the unchanged validator: search
  attempt IDs are not valid `coverage.target_ids`.
- MIT licensing with the owner-confirmed name Illia Yarats.

The optional JSON schema remains `genealogy-handoff-1`; the validator's previous
notes/reason and accessed_at fixes are retained. This edition follows the local
0.3 integration and subsequent contract corrections. It is a prepared candidate;
no public release, installation or main-branch merge is implied.
