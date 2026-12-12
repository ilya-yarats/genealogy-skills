# Developing Genealogy Skills

Genealogy Skills is a family of independently usable skills for family-history
work. Changes should help a specific task while preserving source attribution,
case boundaries and user control. The current family contains three skills;
there is no required coordinator or automatic workflow engine.

## Propose a focused change

Describe the task, current behavior, desired result and a small reproducible
example. Use invented people and records where possible. A useful report says
which skill and package version were used, which host/tools were available,
what was actually read and what remained unavailable. Remove private data and
access-bearing links before sharing. Keep any original response unchanged in
private evidence storage; label a redacted public copy and record what changed.

The repository is [ilya-yarats/genealogy-skills](https://github.com/ilya-yarats/genealogy-skills).
Use [issues](https://github.com/ilya-yarats/genealogy-skills/issues)
for a reproducible problem or proposal, and
[pull requests](https://github.com/ilya-yarats/genealogy-skills/pulls) for a focused change.
Base proposed changes on the current `main` branch and submit them through a
pull request. [v0.3.4](https://github.com/ilya-yarats/genealogy-skills/releases/tag/v0.3.4)
is published from `04ec7c0cde6cc2df4a159271724561a0b5138761`. Keep that tag and
its assets unchanged; prepare reviewed changes for a later release.
Do not include private family records or unredacted responses.

## Decide where a change belongs

| Change | Preferred home |
|---|---|
| Correction to an existing task's decisions or behavior | That skill's instructions, with evidence for the correction |
| Regional source guidance or an additional worked case | A focused reference or example for the existing skill |
| Shared handoff or case-context rule | Canonical contract, then all three skill-local copies together |
| Distinct recurring task with different inputs and outputs | A new-skill proposal, reviewed before implementation |
| Host-specific setup or metadata | A host adapter or installation guidance, keeping the core workflow portable |

A new-skill proposal should give its trigger, input, output, exclusions and the
reason an existing skill cannot handle the task cleanly. Include a realistic
example and a way to judge success. Potential directions such as record
transcription, interview preparation or sourced family narratives are ideas to
validate, not implemented skills or promised releases.

Keep the existing skill IDs stable. Prefer a descriptive `genealogy-...` name
for new family members when it accurately describes the task; a new naming
preference is not a reason to rename published skills. A folder name must match
its `SKILL.md` name. Explain renames, file-path changes and migration effects
before releasing them.

## Preserve the family contract

- Each skill must work from its own folder. Include the references, scripts and
  license it actually needs; do not require a sibling skill, private application
  or unpublished family archive.
- Keep shared contract text synchronized. In the maintainer source, `contracts/`
  is authoritative; update its skill-local copies and run the bundle check.
  Do not introduce cross-folder runtime links to avoid copying a shared reference.
- Preserve same-case IDs, source locators, original precision, corrections and
  evidence dependence. A same-name candidate is not automatically the same person.
- Keep proposal, evidence assessment, owner acceptance and execution permission
  separate. Neither a successful test nor a ready handoff grants permission to
  search, contact people, publish or change a tree.
- Keep the existing DNA exclusion and minimize living-person data. A proposal
  to expand a boundary needs its own review; packaging changes do not expand it.
- Pass the actual previous result and required source material when switching
  skills or chats. Restate the current request and access scope; do not assume
  that another context loaded them or that a status field grants permission.

## Verify what changed

For documentation-only changes, check the instructions, relative links, examples
and export contents. For behavior changes, choose realistic success, ambiguity
or boundary cases relevant to the changed decision. Add a regression for an
observed code defect. Do not add tests that merely assert wording or weaken a
validator to accept a failed response.

When a fresh agent execution is warranted, retain its exact inputs, skill version,
first output and limitations. Keep expected answers out of the executor context.
Separate structural validation from source-based assessment. Record who assessed
the result and what was tested; an author-reviewed example is not an independent
benchmark. Preserve failures and compare a later run separately. Do not rewrite
historical responses or rehash old evidence as if it were the original.

For handoffs, check that required people, claims, sources and unresolved questions
survive the transition. Keep searches as performed, inherited or planned according
to what happened. Test case isolation where relevant. A follow-up may revise an
assessment with a stated reason; it must not silently erase the earlier evidence.
The bundled workflow deliberately retains its prior records unchanged to make
this continuity easy to inspect; append-only data is not a universal schema rule.

State host compatibility per tested surface. A schema PASS does not prove source
truth, implicit discovery, live archive access or improvement over an agent without
the skill. Do not introduce a universal test-count or score threshold without a
reason tied to the task.

## Commands: release, GitHub source and integration checkout

From an extracted release, Python 3.10+ and its standard library are enough for:

```sh
python3 tools/verify_genealogy_package.py
python3 tools/validate_genealogy_handoff.py examples/workflow/01-interview-result.json examples/workflow/02-research-result.json examples/workflow/03-review-result.json
```

These check the delivered artifact and example structure. They do not install
anything. The manifest describes the shipped bytes, so an intentional local edit
will fail the integrity check until a maintainer builds a new release. Validate
an edited JSON with the handoff validator directly; do not alter a released
manifest merely to conceal a failed check.

The clean GitHub source tree includes the skills, examples, repository checker,
plugin packaging tools/templates and focused tests. It does not contain a frozen
`MANIFEST.sha256` or `RELEASE.json`.
With Python 3.10+ and Git available, run from that checkout's root:

```sh
python3 -B tools/check_genealogy_repository.py
python3 -B -m unittest discover -s tests -p 'test_genealogy*.py' -v
python3 -B tools/check_genealogy_evals.py
```

The checker reads the current files and checkout revision, builds a consumer
package in a temporary directory and checks its structure, examples, links,
licenses and generated manifest. It rejects unexpected files, symlinks and
common private-path/credential patterns. Keep personal notes outside the tree.
Intentional source edits are checked as new content; they do not require changing
a shipped manifest. This is validation, not a committed-release build or proof
that an edited checkout is clean. For a source export without `.git`, pass
`--source-commit <full-source-sha>` from the delivery receipt explicitly.

The GitHub Actions workflow runs these commands and the offline plugin
build check below for pushes, pull requests and manual dispatch. Its matrix is Linux/Python 3.10, macOS/Python 3.14
and Windows/Python 3.14. Actions are pinned to full commits; the token has only
`contents: read`, checkout credentials are not persisted, and no release, install
or merge step is present. No dependencies beyond Python's standard library are
needed by these checks. Symlink rejection tests report a skip if the OS does
not permit creating a test symlink. [Main CI 42525237017](https://github.com/ilya-yarats/genealogy-skills/actions/runs/42525237017)
passed all three jobs on `04ec7c0`, with 44 tests per job and no skips. This is one
44-test suite executed in three environments; it does not prove agent-host
compatibility. Required checks are already configured for public main.

### Build and check plugin ZIPs from a source checkout

The public source includes both plugin profiles under
`release/genealogy/plugins/`, their pinned schema/license, the builder/verifier,
an offline build-check helper and plugin regressions. These are source templates,
not a loaded plugin. The template README's skill-local links are intended for the
built archive root rather than the template's source directory.

From a committed Git checkout root with Python 3.10+ and Git available, use new
output paths outside the checkout:

```sh
python3 -B tools/build_genealogy_plugin.py ../genealogy-skills-0.3.6-openai.zip --target openai
python3 -B tools/verify_genealogy_plugin.py ../genealogy-skills-0.3.6-openai.zip --target openai
python3 -B tools/build_genealogy_plugin.py ../genealogy-skills-0.3.6-anthropic.zip --target anthropic
python3 -B tools/verify_genealogy_plugin.py ../genealogy-skills-0.3.6-anthropic.zip --target anthropic
```

The builder uses the checkout's full `HEAD` SHA and requires its inputs to match
that commit. Commit reviewed inputs first; a source SHA supplied to a checker
does not replace this committed-input requirement. Existing output files are
never overwritten. Do not change a generated manifest to conceal changed bytes.
Keep previous archives and record the printed SHA-256 with each filename in a
plain-text checksum file. Where available, `sha256sum` or `shasum -a 256` computes
those values independently. Use `sha256sum -c <checksum-file>` or
`shasum -a 256 -c <checksum-file>` to verify a saved checksum file.

For the complete offline packaging gate, choose a new directory outside the
checkout and run:

```sh
python3 -B tools/check_genealogy_plugin_builds.py --output-dir ../genealogy-plugin-check-0.3.6
```

The helper builds each profile twice, verifies actual ZIPs and extracted files,
compares unchanged runtime files and repeated hashes, and checks that verification
leaves the extracted files unchanged. It uses Python's standard library and Git,
without client installation, plugin loading, authentication, network or model
calls. CI runs this check in the runner's temporary directory and does not upload
release assets. This gate proves packaging behavior, not native host compatibility.

### Rebuild the published consumer and source ZIPs

`tools/build_genealogy_release.py` belongs to the separate canonical integration
checkout; it is not a command available in this public repository. The public
modules do provide the source inventory and consumer projection. The following
recipe rebuilds the frozen v0.3.4 assets using only files committed at its exact
source revision. It does not package a newer or edited checkout as v0.3.4.

Use a separate clean clone checked out at
`04ec7c0cde6cc2df4a159271724561a0b5138761`, Python 3.10+ and Git. Run from that
clone's root, choosing a new output directory outside it. The recipe rejects
unexpected files, symlinks, changed tracked inputs, a different revision and an
existing output directory. It generates historical preparation metadata exactly
as the published archive did; those status fields do not undo its publication.

```sh
python3 -B - ../genealogy-rebuild-v0.3.4 <<'PY'
from pathlib import Path
import subprocess
import sys
import zipfile

root = Path.cwd().resolve()
sys.path.insert(0, str(root / "tools"))
import check_genealogy_repository as repository
import verify_genealogy_package as package

revision = "04ec7c0cde6cc2df4a159271724561a0b5138761"
if repository.source_revision(root) != revision:
    raise SystemExit("Use a clean checkout of the exact v0.3.4 source commit")
source = repository.collect(root)
for name, data in source.items():
    committed = subprocess.check_output(["git", "show", revision + ":" + name])
    if data != committed:
        raise SystemExit("An input differs from the selected source commit")
errors = repository.verify(root, revision)
if errors:
    raise SystemExit("; ".join(errors))
consumer = repository.consumer_payloads(source, revision)
output = Path(sys.argv[1]).resolve()
if output == root or root in output.parents:
    raise SystemExit("Choose an output directory outside the checkout")
output.mkdir(exist_ok=False)
for suffix, files in (("", consumer), ("-github", source)):
    wrapper = "genealogy-skills-0.3.4" + suffix
    path = output / (wrapper + ".zip")
    with path.open("xb") as stream, zipfile.ZipFile(stream, "w") as archive:
        for name, data in sorted(files.items()):
            info = zipfile.ZipInfo(wrapper + "/" + name, (2026, 11, 6, 0, 0, 0))
            info.create_system = 3
            info.external_attr = 0o100644 << 16
            info.compress_type = zipfile.ZIP_DEFLATED
            archive.writestr(info, data, compresslevel=9)
    print(path.name, len(files), package.digest(path.read_bytes()))
PY
```

For the published inputs, the recipe produces 82 consumer and 102 source members.
The following SHA-256 values were reproduced on macOS arm64 with CPython 3.14.0
and zlib 1.2.12; compare with the release's `SHA256SUMS.txt`:

```text
9430d10b5eaf32d55fd76d61e6c25fdaa02f1a2c4286b8dc74f68601ab32f259  genealogy-skills-0.3.4.zip
0cd894dc594514843f55817dea5bdbd9987310476fd7e3078635048c8b056f12  genealogy-skills-0.3.4-github.zip
```

ZIP byte identity is verified for repeated builds in the same tested environment.
A single cross-platform ZIP hash is not established: the existing Windows CI
plugin ZIP hashes differ from Linux/macOS, while repeat builds within each job
and verified contents pass. The cause is unresolved. Do not relabel a differing
ZIP with a published checksum or treat that checksum as a platform-independent
content manifest. Keep the printed hash, Python/zlib versions and environment
with each rebuild. To inspect results, extract into a new directory and run
`tools/verify_genealogy_package.py` for the consumer, or
`tools/check_genealogy_repository.py --source-commit 04ec7c0cde6cc2df4a159271724561a0b5138761`
for the source root. Neither path installs skills or runs a model.

### Additional canonical integration checks

Until an explicit source transition, maintainers work in the designated
integration checkout identified by its `AGENTS.md`
and `docs/HANDOFF.md`. That checkout additionally contains canonical contracts,
historical evaluations, broader tests and the consumer/source-export builder; the consumer archive omits those
maintenance-only files. Follow its root README for Python 3.11+ and development
dependencies. With that environment already available, run from the source root:

```sh
python3 tools/validate_skills.py skills/genealogy-researcher skills/family-interview-to-tree skills/genealogy-evidence-review
python3 tools/check_genealogy_bundle.py
python3 tools/check_genealogy_release.py
python3 -m unittest discover -s tests -q
```

Run any changed skill's relevant tests as well. Review the complete diff and
confirm that historical outputs and unrelated skills remain unchanged. Record
checks and unresolved limits in the existing verification and handoff documents.
There is one authoritative development source. Reconcile an accepted GitHub
patch into that checkout and regenerate the export; do not maintain two divergent
runtime copies. This preparation does not move source authority to GitHub.

## Reproduce the synthetic evaluations

The public [evaluation set](evals/README.md) contains exact inputs, separate
rubrics, first-output copies with declared redactions and run identities. `check_genealogy_evals.py`
checks their hashes and recorded structural outcomes; it does not independently
establish semantic grades. To repeat an execution, use only one skill and case
input, keep rubrics and previous responses away from the executor, save the first
response unchanged, then assess it against its source and rubric separately.
Record the actual model/client, tools, runtime/input hashes and deviations.
Never label a repaired output as the original or a historical run as a fresh one.

English is the editorial language. Preserve original names, quotations and
multilingual fixtures. Review translation/editorial quality separately from
privacy: an alphabet is neither a private-data detector nor a quality test.
Keep family material and access-bearing links outside the public tree. A real
failure should yield a minimal synthetic analogue, not a copied private case.

## Version and release deliberately

Use one collection version while the skills share this maintenance/release cycle.
The optional data format has its own version, currently `genealogy-handoff-1`.
Do not change that schema identifier just because README or examples changed.

For the current pre-1.0 collection, use a patch increment for compatible fixes or
documentation/example updates, and a minor increment for added skills or material
capability changes. An incompatible handoff change requires an explicit new schema
version, migration guidance and compatibility checks for affected consumers;
announce incompatibilities even before 1.0. Revisit independent skill versions
only if their release cycles actually diverge.

Update release notes and the explicit export file list for new distributable
files. The additional consumer/source-export builder remains a canonical
integration-checkout tool. Commit reviewed source inputs there before building,
then run:

```sh
python3 tools/build_genealogy_release.py .local/releases/genealogy-skills-0.3.6.zip
python3 tools/build_genealogy_release.py --github .local/releases/genealogy-skills-0.3.6-github.zip
```

For a later version, update the package version and filename first. The builder
requires a new output path and will not overwrite an existing ZIP. Verify the
extracted package, its source revision and checksums; retain the previous release.
Keep MIT notices with owned material and separately identify any third-party
content. Never export private archives, raw local paths, unrelated skills or the
mixed source repository's old Git history. The GitHub export includes CI and
source checks and excludes generated release identity/manifest files. It is a
clean file tree, not an initialized Git repository. Keep its source SHA and ZIP
checksum in the delivery receipt; eventual public Git history starts separately.

Building, merging, installing and publishing are separate actions. The maintainer
must have the appropriate authorization for each; passing checks alone does not
publish a release or authorize a main-branch merge.
