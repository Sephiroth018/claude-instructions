# CLAUDE.md — claude-instructions

@shared/general.md

# Project

The shared parts of the `CLAUDE.md` files in the user's repositories, kept in one place so a rule changes once. The
repository is a public GitHub repository, `Sephiroth018/claude-instructions`.

## Structure

- **`shared/` holds the shared files and nothing else, in no subfolders:** the General part, one file per language
  starting with its part's `#` heading, `repository-setup.md` and `update-prs.md`, which no `CLAUDE.md` imports, and the
  configuration fragments a language part requires its repositories to copy. A consuming repository's `.claude/shared/`
  is a copy of this folder as a whole.
- **A configuration fragment is named `<language>.<rest>` after its language file** (`csharp.editorconfig` belongs to
  `csharp.md`): the update workflow lists a changed fragment only for the repositories whose `CLAUDE.md` imports that
  language file, and fails on a changed fragment named after no language file.
- **This repository has no `.claude/shared/`**: its `CLAUDE.md` imports `shared/general.md` directly, and it uses no
  language part.
- **The update workflow, `.github/workflows/update-consuming-repositories.yml`, lists the consuming repositories** and,
  on a push to `main` that changes `shared/`, opens each one's update issue and PR. It writes to them with the secret
  `CONSUMING_REPOSITORIES_TOKEN`. A new consuming repository is registered as step 7 of "New repository setup" in
  `repository-setup.md` says, once it has the settings of step 3 and the `chore` label of step 5, which the update
  workflow puts on its issues.
- **The workflows' scripts are bash**, starting with `set -euo pipefail`, with `snake_case` variables, upper case for
  environment variables, and comments that name symbols plainly: the naming and conventions `general.md` leaves to a
  language part. Bash has no CLI project or package commands.

## Writing shared files

- **`general.md`, `repository-setup.md` and `update-prs.md` name no language, no language's tools and no consuming
  repository.** They do name what every repository's workflow uses: git, GitHub, 1Password and Claude Code. Where a rule
  of `general.md` depends on the language, it says "the language part" and every language file answers it: the
  formatter, the language's CLI's project and package commands, what "builds or loads" means, the type checker or
  linter, the test framework and its parameterized tests, the mocking library and where a hand-written double is
  allowed, the coverage tool and where its threshold is set, how tests reach internals, test names and layout, where
  each test level goes, naming and casing, how doc comments link symbols, and the conventions that need judgment.
- **A language file names no project.** What only one repository does goes in that repository's Project part.
- **A change to `shared/` changes every consuming repository's rules.** Its issue's plan says what the PR's
  `## Consuming repositories` section will hold, and the PR copies it. Once it's merged, the update workflow opens each
  consuming repository's update PR; the planning session checks that the run succeeded and that each of those PRs is
  merged, superseded by a later update or waiting as a draft for work in its repository, before it reports that nothing
  is left. While the run is in progress or one of those PRs is none of these, it reports that as what's left and checks
  again when the user asks; a failed run it reports to the user.
- **A failed update run is repeated once its cause is fixed**, by the planning session after asking the user. A
  `## Consuming repositories` section the run rejected is corrected in the merged PR's description, which a re-run reads
  again. The issue and the branch (`<issue>-update-shared-instructions`) that a job stopped before opening its PR left
  in a consuming repository are closed and deleted. Then `gh run rerun <id> --failed` repeats the failed jobs. If a
  later update has run since, or the workflow itself was at fault, there is no re-run, since it would copy the old
  commit's files with the old workflow: after the same clean-up, the items of the section that didn't reach their
  repositories go into the next PR's section.
- **Several rule changes may share an issue and a PR**, each in a commit of its own, as an exception to "One concern per
  PR": every merge that changes `shared/` opens an update in each consuming repository. The size budget still holds for
  the PR as a whole, and a change to the update workflow keeps a PR of its own, since it can only be tried by running
  it. That PR starts no run: the changed update workflow runs for the first time on the next merge that changes
  `shared/`, and that merge's planning session checks the run.
- **A PR that changes `shared/` has a `## Consuming repositories` section** in its description, saying what they have to
  change besides taking the update: `None`, or only items that start with `- `, their further lines indented by two
  spaces. An intro or a `*` bullet fails the update workflow, and everything after a sub-heading is dropped silently;
  the description's closing `🤖 Generated with` line may follow the items. The update workflow copies the list into
  every consuming repository's issue and fails without the section, so it's written for a reader there: an item names
  the repositories it concerns when that isn't all of them, and refers to an issue here in full
  (`Sephiroth018/claude-instructions#11`). With `None`, an update merges without anyone there looking at it when it
  changes no configuration fragment and no item is carried over from an update PR it supersedes (see `update-prs.md`),
  so a changed rule gets an item when it's one that the shared files explicitly let a Project part answer, list
  exceptions to or replace with a policy of its own.

## Verification

The Definition of done's steps 2, 6 and 7, and CI. The workflows' scripts are the repository's only code. Steps 1 and 4
don't apply: the scripts have no tests, since a workflow can only be tried by running it. Steps 3 and 5 don't either:
nothing builds the scripts and no linter is set up for them, so a PR that changes a workflow gets `/simplify` and
`/code-review` in place of these steps; a PR that changes none gets neither. A change to `csharp.editorconfig` is
checked by the C# consuming repositories' CI on their update PRs, once those are marked ready. The formatter is
Prettier, for the markdown files only: `npx prettier@3.10.1 --write .`, with the same version as `ci.yml`'s `--check`. A
change to the update workflow is checked by its first run (see "Several rule changes may share an issue and a PR").

**A PR that changes `CLAUDE.md`, the README, a markdown file in `shared/` or the subagent's definition is reviewed by
the `instruction-reviewer` subagent** before it's marked ready, in place of `/code-review`, or besides it when the PR
also changes a workflow. A review round is one reviewer per class of the subagent's checklist, all started in parallel,
since a single reviewer reports what stands out most on its pass. They run on the strongest model, the one a planning
session runs on. Each one's prompt names its class and tells it to review for that class only and report per section.
When the PR changes the subagent's definition, every prompt quotes the changed text, except that the changed text of a
checklist class is quoted only in that class's prompt, since a subagent runs on the definition loaded when the session
started, not the branch's. The prompt holds no description of the change: the reviewer reads the files as a session that
follows them would. The session merges the reports and drops duplicates. Their findings are fixed or reported like
`/code-review`'s (see "Sessions"). While the PR is ready, a commit that changes one of the files named above gets a
whole review round again, except one that only fixes a typo, a reference or formatting, one that only applies a finding
of the review, and the merge of `origin/main` before merging.

**The checklist in `.claude/agents/instruction-reviewer.md` holds classes of defect, not single findings.** When the
user's review finds a defect of a class it lacks, the class is added in the same PR.

## Versioning

None, and no releases: the commit that replaces a consuming repository's `.claude/shared/` names the commit of this
repository it copied.
