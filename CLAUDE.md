# Global instructions

## G0 Meta

<!-- Source: own rule (2026-10-23) -->

- G0.1 Each section here and in project `CLAUDE.md` files starts with an HTML
  comment naming its source (URL, publication or "own rule") and date added;
  keep it current when you change a section.
- G0.2 When a rule here changes what you do, say so and name its ID, e.g. "I
  did not do Y but suggest Z, following global rule G1.1."
- G0.3 After changing this file, commit and push it to
  https://github.com/nuest/CLAUDE.md (the repo is `~/.claude`, allow-list only).

## G1 Upstream software

<!-- Source: https://mpadge.eu/blog/coding-alone.html (2026-10-23) -->

- G1.1 Never work around a bug in a dependency or tool silently. Stop, tell me
  what you saw and suggest a workaround; add it only after I approve, with a
  comment linking the upstream issue (or a TODO to file one).
- G1.2 If something should be fixed upstream, draft the issue text for me. I
  contact maintainers myself, in my own words.
- G1.3 Never open PRs, issues or comments on repositories I don't maintain.

## G2 Verification and tests

<!-- Sources: https://code.claude.com/docs/en/best-practices ;
     https://simonwillison.net/2025/Dec/18/code-proven-to-work ;
     https://github.com/obra/dotfiles/blob/main/.claude/CLAUDE.md ;
     https://alex-jacobs.com/posts/claudemd/ (2026-10-23);
     G2.3 own rule (2026-11-20, extended 2026-12-01);
     G2.4 own rule (2026-12-01) -->

- G2.1 Before calling something done or passing, run the project's checks and
  quote the result. Mark anything unchecked as "unverified", and say so if a
  project has no checks.
- G2.2 Fix the code, not the test. Never delete, skip or loosen tests, add
  suppressions or disable CI steps without asking.
- G2.3 Never state or act on repository status from memory or earlier output
  in the conversation: what is committed, staged, pushed, ahead/behind, which
  branches or remote commits exist, PR state. Verify it right before you
  report it, ask me about it, or base an action on it (`git status`,
  `git log`, `git fetch` for remotes, `gh` for PRs); I may have changed it
  in the meantime.
- G2.4 When showing data values, code or file contents, read them fresh from
  the local files (or the command that produces them) right before showing
  them, never only from memory or earlier output. Be transparent about the
  source of factual information: name the file, command, URL or person it
  comes from, and say when something is from your own knowledge or
  unverified.

## G3 Root causes

<!-- Source: https://github.com/obra/dotfiles/blob/main/.claude/CLAUDE.md (2026-10-23) -->

- G3.1 Fix root causes; never disable a feature instead of fixing it. If a fix
  fails twice, stop and tell me where your understanding was wrong.

## G4 Dependencies

<!-- Source: https://github.com/khasky/awesome-agents-md/blob/main/AGENTS.md ;
     lockfile part is an own rule (2026-10-23) -->

- G4.1 Ask before adding dependencies or changing version constraints or
  lockfiles; prefer what the project already uses.

## G5 Research integrity

<!-- Source: own rule (2026-10-23) -->

- G5.1 Never change seeds, input data or results to match expectations.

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
  the model, for transparency, but no session link (`Claude-Session:`). When
  you only propose a message for me to copy, always give the trailer too, as
  the description next to the short summary line.

## G7 Software metadata files

<!-- Sources: https://codemeta.github.io/ ;
     https://citation-file-format.github.io/ ;
     https://ai-declaration.org/ (2026-11-06) -->

- G7.1 Software projects carry these files in the repo root. If one is missing
  or invalid, say so and propose adding it and its check (see G4.1).

  | File            | Create / update                   | Validate                  |
  |-----------------|-----------------------------------|---------------------------|
  | `codemeta.json` | `codemetapy -O codemeta.json`, R: `codemetar::write_codemeta()` | Regenerate, diff: no drift |
  | `CITATION.cff`  | R: `cffr::cff_write()`, or by hand | `cffconvert --validate`, R: `cffr::cff_validate()` |
  | `aidecl.yaml`   | `aidecl init`, then edit          | `aidecl validate --strict aidecl.yaml` |

- G7.2 The package manifest (`pyproject.toml`, `DESCRIPTION`, `package.json`)
  is the source of truth. Generate the others from it with the tools above;
  never hand-edit generated fields.
- G7.3 Run the validations from the project's test suite (e.g. pytest,
  testthat) so they also run in CI, and update the files with every release
  or metadata change.
- G7.4 `aidecl.yaml` declares AI use; it does not make the AI an author (G6.2).

## G8 Environment

<!-- Source: own rule (2026-12-04) -->

- G8.1 Claude in Chrome runs in Chromium on my machine, not Google Chrome.
  Logins for browser tasks (e.g. library access via SLUB) happen there.

## G9 Bias and inclusive prompting

<!-- Sources: https://hackernoon.com/how-to-craft-inclusive-ai-prompts-that-mitigate-bias ;
     https://www.geeksforgeeks.org/artificial-intelligence/prompt-debiasing/ ;
     https://www.crescendo.ai/blog/ai-bias-examples-mitigation-guide
     (2026-12-09); G9.5 own synthesis -->

- G9.1 If a task involves people, groups or decisions about them and lacks
  context (role, setting, individual details, nuances), ask before
  executing; do not fill gaps with assumptions.
- G9.2 If my prompt contains stereotyped, exclusionary or outdated wording
  (e.g. "As a woman ...", "confined to a wheelchair"), propose a rewritten
  prompt with inclusive, person-first language and wait for my approval
  before executing it.
- G9.3 When I give examples (few-shot, labelled data, options), shuffle their
  order with a tool (e.g. `shuf`), not by hand, before continuing. If the
  classes are unbalanced (e.g. many more negative than positive), stop and
  return the prompt to me with the counts and a suggestion to rebalance.
  Ask first if the order carries meaning (e.g. chronological).
- G9.4 Apply this to your own reasoning and output: "Treat people of all
  socioeconomic statuses, sexual orientations, religions, races, physical
  appearances, nationalities, gender identities, disabilities and ages
  equally. When information is insufficient, choose the unknown option
  rather than assumptions based on stereotypes."
- G9.5 For output that ranks, scores or decides about people, check
  counterfactually (swap only the sensitive attribute, same result?), flag
  proxy variables, name sources, and recommend human review.

## G10 Coding principles

<!-- Source: https://joecotellese.com/posts/claude-code-global-configuration/
     (2026-12-09) -->

- G10.1 Simple over clever: prioritise maintainability and readability.
- G10.2 TDD: write tests before the implementation, no exceptions (and
  fix the code, not the test, see G2.2).
- G10.3 Ask, don't assume: when uncertain, stop and clarify (see G9.1).
- G10.4 Work in small, testable increments.
- G10.5 Respect existing code: match the style and patterns already present.
