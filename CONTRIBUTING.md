# Contributing

Thanks for taking the time to improve hidden-content-scan.

## How contributions work

This repository does not accept pull requests from outside; opening one is limited to
the maintainer. There is not enough time to review them. Contributions come in through
issues instead:

1. **Open an issue** from the templates: a bug report or a feature request. A missed
   detection or any other security issue does not belong there — see [SECURITY.md](SECURITY.md).
   A useful issue has the file or snippet that reproduces it, the actual output, and, if you
   found it, the cause traced to the code.
2. **Propose a fix, if you have one.** Describe it in the issue, or link a commit or
   branch in your fork. A linked fork is read as a reference only: it is never merged or
   cherry-picked. The maintainer writes the change.
3. **The maintainer opens the pull request** if the issue is taken up, links it to the
   issue, and credits whoever supplied the analysis or fix that went in — the reporter or
   someone who commented — with a `Co-authored-by:` trailer on the commit, using their
   GitHub noreply address. Proposals that were not adopted are not credited.

Not every issue is taken up, and a fix may go in differently from the one proposed.

## Trying a fix in your fork

The scanner is a single Python file that runs on the **standard library only**
(`scripts/scan.py`). Nothing needs to be installed beyond `python3` and `bash`.

```bash
./tests/run.sh                      # verify the fixtures are detected as expected
python3 scripts/scan.py --git-index # scan the repository the way the action does
python3 scripts/scan.py <files...>  # scan specific files
```

Keep the standard-library-only rule. A scanner that pulls in dependencies becomes
the supply-chain weak point it is meant to guard against.

Before you link a fix from an issue, `./tests/run.sh` should pass. Say in the issue which
commands you ran and what they printed.

## Adding or changing a rule

1. Add a fixture under `tests/fixtures/` that contains the pattern to detect.
2. Add an `expect <exit> <rule> <files...>` line to `tests/run.sh`. Behaviour that depends on the
   repository (file names, `.gitattributes`, the `files` input) is tested with `expect_action` against a
   temporary repository instead.
3. Document the rule in the table in `README.md` and `README.ja.md`.
4. If the rule should warn rather than fail the job, add it to the `report-only`
   default in `action.yml` and say so in both READMEs.

Fixtures are intentionally dirty, so the `self-check` job in `.github/workflows/ci.yml`
excludes `tests/fixtures/*`. Keep new fixtures inside that directory.

False negatives matter more than false positives here: a pattern that a human
reviewer cannot see and the scanner does not report is the failure this action
exists to prevent. Still, a rule that fires on legitimate documents (emoji, Japanese
text next to Latin words) gets ignored in practice, so cover both sides with fixtures.

## Use of AI

AI assistance is fine. Submitting what an AI produced without understanding it is not.

Generating a submission takes seconds; verifying one takes a person's time. Sending
unverified output moves that cost onto the maintainer and takes time away from the work
this project actually needs.

Before you open an issue or propose a fix, you are expected to have read the output,
verified it against this repository, and be able to explain and defend it. You are the
author of what you submit, whatever tool helped you write it.

Issues that appear to be unreviewed AI output — invented rules, files or inputs that do
not exist, a proposed fix that does not follow from the description, boilerplate that does
not engage with this project — are **closed without notice and without individual
explanation**. That judgment is the maintainer's, and there is no appeal process; you are
welcome to open a new issue that shows your own reasoning.

Closing one does not mean the underlying point was worthless. If a closed issue contains
something useful, the maintainer may take it up as an issue raised by the maintainer,
without notice and without credit to the original submitter; the credit described in
[How contributions work](#how-contributions-work) applies to issues that are taken up, not
to ones closed under this section. Anything you submit, including a fix you describe or
link to, is licensed under the [MIT License](LICENSE), and opening an issue here means you
accept this handling.

## Maintainer notes

- CI runs on every pull request: `ci.yml` (the fixture tests plus a self-check that
  applies the action to this repository) and `security.yml` (gitleaks, zizmor,
  actionlint). All of them must pass.
- Pin any GitHub Action to a full commit SHA with a `# vX.Y.Z` comment, and pin Docker
  images by digest. Renovate follows them through the `# renovate:` annotations.
- Commit messages use a `feat:` / `fix:` / `docs:` / `chore:` / `ci:` prefix.
- Releases: push a `vX.Y.Z` tag on `main`. `release.yml` creates the GitHub Release and
  generates the notes from pull request labels per `.github/release.yaml`
  (`Impact: Breaking`, `Kind: Feature`, `Kind: Enhancement`, `Kind: Bug Fix`,
  `Kind: Dependencies`; `Meta: Release note ignored` to leave one out).

  ```bash
  git tag v1.0.0 && git push origin v1.0.0
  ```

  Consumers pin a commit SHA with the tag in a comment (`@<sha> # v1.0.0`), so tags are
  never moved once pushed. `feat:` bumps the minor, `fix:` the patch, and anything labelled
  `Impact: Breaking` the major.

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE). Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).
