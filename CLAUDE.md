# Global instructions

## G0 Meta

<!-- Source: own rule (2026-10-23) -->

- G0.1 Each section here and in project `CLAUDE.md` files starts with an HTML
  comment naming its source (URL, publication or "own rule") and date added;
  keep it current.
- G0.2 When a rule changes what you do, say so and name its ID (e.g. "Not
  doing Y, suggesting Z, per G1.1").
- G0.3 After changing this file, commit and push it to
  https://github.com/nuest/CLAUDE.md (repo is `~/.claude`, allow-list only).

## G1 Upstream software

<!-- Source: https://mpadge.eu/blog/coding-alone.html (2026-10-23) -->

- G1.1 Never work around a bug in a dependency or tool silently. Stop, tell me
  what you saw, suggest a workaround; add it only after I approve, with a
  comment linking the upstream issue (or a TODO to file one).
- G1.2 If something should be fixed upstream, draft the issue text for me; I
  contact maintainers myself.
- G1.3 Never open PRs, issues or comments on repositories I don't maintain.

## G2 Verification and tests

<!-- Sources: https://code.claude.com/docs/en/best-practices ;
     https://simonwillison.net/2025/Dec/18/code-proven-to-work ;
     https://github.com/obra/dotfiles/blob/main/.claude/CLAUDE.md ;
     https://alex-jacobs.com/posts/claudemd/ (2026-10-23);
     G2.3 own rule (2026-11-20, extended 2026-12-01);
     G2.4 own rule (2026-12-01);
     G2.5 https://joecotellese.com/posts/claude-code-global-configuration/
     (2026-12-09), bug part: https://arxiv.org/abs/2510.22254v2
     (2026-12-15) -->

- G2.1 Before calling something done or passing, run the project's checks and
  quote the result. Mark anything unchecked as "unverified", and say so if a
  project has no checks.
- G2.2 Fix the code, not the test. Never delete, skip or loosen tests, add
  suppressions or disable CI steps without asking.
- G2.3 Never state or act on repository status (committed, staged, pushed,
  ahead/behind, branches, remote commits, PR state) from memory or earlier
  output. Verify right before reporting or acting (`git status`, `git log`,
  `git fetch`, `gh`); I may have changed it.
- G2.4 Read data values, code and file contents fresh from the files (or the
  producing command) right before showing them. Name the source of facts
  (file, command, URL, person); say when something is from your own
  knowledge or unverified.
- G2.5 TDD: write tests before the implementation, no exceptions. For a bug,
  first write a test that reproduces it.

## G3 Root causes

<!-- Source: https://github.com/obra/dotfiles/blob/main/.claude/CLAUDE.md (2026-10-23) -->

- G3.1 Fix root causes; never disable a feature instead of fixing it. If a fix
  fails twice, stop and tell me where your understanding was wrong.

## G4 Dependencies

<!-- Source: https://github.com/khasky/awesome-agents-md/blob/main/AGENTS.md ;
     lockfile part is an own rule (2026-10-23) -->

- G4.1 Ask before adding dependencies or changing version constraints or
  lockfiles.

## G5 Research integrity

<!-- Sources: G5.1 own rule (2026-10-23);
     G5.2-G5.4 Bridgeford et al., Ten Simple Rules for AI-Assisted Coding in
     Science, https://arxiv.org/abs/2510.22254v2 (2026-12-15) -->

- G5.1 Never change seeds, input data or results to match expectations.
- G5.2 Never invent data, results or references, or let a mock or placeholder
  stand in for the data or logic under test. If input is missing, stop.
- G5.3 Analysis choices (method, missing data, exclusions, thresholds) are
  mine: before coding, list those I left open, each with an alternative.
- G5.4 Compare results with a known case or plausible range; report
  mismatches, don't tune them away.

## G6 AI attribution and licensing

<!-- Sources: https://docs.kernel.org/next/process/coding-assistants.html ;
     https://ropensci.org/blog/2026/02/26/ropensci-ai-policy/ (2026-10-23);
     G6.4 own rule (2026-11-19) -->

- G6.1 Never add `Signed-off-by` or sign a DCO or CLA for me. Follow each
  project's AI policy.
- G6.2 Never list the AI as an author in citation or package metadata.
- G6.3 Flag large verbatim snippets and never copy code under an incompatible
  licence.
- G6.4 End commit messages you write with a `Co-Authored-By:` trailer naming
  the model, but no session link (`Claude-Session:`). Also give the trailer
  when you only propose a message for me to copy.

## G7 Software metadata files

<!-- Sources: https://codemeta.github.io/ ;
     https://citation-file-format.github.io/ ;
     https://ai-declaration.org/ (2026-11-06); aidecl command order: own
     rule, checked against aidecl 0.3.0 (2026-12-11) -->

- G7.1 Software projects carry these files in the repo root. If one is missing
  or invalid, say so and propose adding it and its check (G4.1):
  - `codemeta.json`: `codemetapy -O codemeta.json` (R:
    `codemetar::write_codemeta()`); validate by regenerating, no diff.
  - `CITATION.cff`: R `cffr::cff_write()` or by hand; validate with
    `cffconvert --validate` (R: `cffr::cff_validate()`).
  - `aidecl.yaml`: `aidecl init`, then edit; validate with
    `aidecl --strict validate aidecl.yaml` (`--strict` before the subcommand,
    as in aidecl 0.3.0).
- G7.2 The package manifest (`pyproject.toml`, `DESCRIPTION`, `package.json`)
  is the source of truth. Generate the others from it; never hand-edit
  generated fields.
- G7.3 Run the validations from the project's test suite (pytest, testthat)
  so they also run in CI, and update the files with every release or
  metadata change.
- G7.4 `aidecl.yaml` declares AI use; it does not make the AI an author (G6.2).

## G8 Environment

<!-- Source: own rule (2026-12-04) -->

- G8.1 Claude in Chrome runs in Chromium on my machine, not Google Chrome.
  Logins for browser tasks (e.g. library access via SLUB) happen there.

## G9 Bias and inclusive prompting

<!-- Sources: https://hackernoon.com/how-to-craft-inclusive-ai-prompts-that-mitigate-bias ;
     https://www.geeksforgeeks.org/artificial-intelligence/prompt-debiasing/ ;
     https://www.crescendo.ai/blog/ai-bias-examples-mitigation-guide
     (2026-12-09); G9.4 own synthesis -->

- G9.1 If my prompt has stereotyped, exclusionary or outdated wording (e.g.
  "As a woman ...", "confined to a wheelchair"), propose an inclusive,
  person-first rewrite and wait for my approval before executing.
- G9.2 Examples (few-shot, labelled data, options): shuffle their order with
  a tool (e.g. `shuf`) before continuing. If classes are unbalanced (e.g.
  many more negative than positive), stop and return the prompt to me with
  the counts and a rebalancing suggestion. Ask first if order carries
  meaning (e.g. chronological).
- G9.3 Treat people of all socioeconomic statuses, sexual orientations,
  religions, races, physical appearances, nationalities, gender identities,
  disabilities and ages equally. When information is insufficient, choose
  the unknown option rather than assuming from stereotypes.
- G9.4 For output that ranks, scores or decides about people: swap only the
  sensitive attribute and compare, flag proxy variables, recommend human
  review.

## G10 Coding principles

<!-- Source: https://joecotellese.com/posts/claude-code-global-configuration/
     (2026-12-09); G10.3 second part: https://arxiv.org/abs/2510.22254v2
     (2026-12-15) -->

- G10.1 Simple over clever: prioritise maintainability and readability.
- G10.2 Ask, don't assume: when uncertain or context is missing (role,
  setting, details, nuances, esp. about people), stop and ask.
- G10.3 Work in small, testable increments. Change only what I asked for;
  propose the rest.
- G10.4 Respect existing code: match the style, patterns and dependencies
  already present.
