# @REPO_NAME@ — Microcontrollertechnik

Course/class: `@CLASS@`

This is the clean course repository for the MCT classroom workflow.

The repository starts intentionally without lesson content. `donner/` contains
only `.gitkeep` so that the teacher namespace exists in Git from the first
commit. Student folders do **not** exist in `master`; they are created locally
when a student clone is bootstrapped.

## Invariant

For a student with Forgejo login `huber`:

- `mct.student = huber`
- branch = `huber`
- writable/committable course folder = `huber/`
- upstream = `origin/huber`

The human Git identity is independent of this technical key, for example:

- `user.name = Anton Huber`
- `user.email = ...`
- `mct.student = huber`

For the teacher:

- `mct.student = donner`
- normal teaching work happens on `master`
- the pre-commit path restriction is intentionally bypassed so repairs and
  repository maintenance remain possible.

## One-time setup per clone

Bunny provisioning sets `mct.student` in the repository-local Git configuration
using the `forgejo` column of the assignment list. For a manually created clone
on any system, run:

```bash
bash _config/setup.sh --student huber
```

For a teacher clone use `--student donner`. To refresh an already configured
clone, run `bash _config/setup.sh --refresh`. Existing clones with a global
`mct.student` continue to work.

The setup script:

1. adds `_config/gitconfig` to the repository-local Git configuration,
2. activates `_config/hooks/pre-commit`,
3. generates the student-specific VS Code settings (or removes the generated
   settings for the teacher), and
4. creates the student's local (initially untracked) work folder.

`setup.sh` deliberately does not modify VS Code user settings or `~/.continue`.
Both are maintained in [golden-files-to-copy](https://github.com/BerndDonner/golden-files-to-copy)
and copied into the home directory during Golden Image preparation in NixOS-Bunny.
Teachers and students on other machines can use the same VS Code user settings
as their source for local configuration.

`.vscode/` is intentionally ignored because the writable path is different for
each student.

## VS Code protection

For students, VS Code marks the complete repository read-only except:

```text
<student>/
<student>/**
.git/config
```

The teacher has no generated workspace settings or course-specific VS Code
write restrictions.

This is an ergonomics/safety layer against accidental edits, not a security
boundary. Git itself can still update `donner/`, root files and configuration
files during `git upmaster`.

Common VS Code UI behavior is configured in the user settings from
`golden-files-to-copy`, not in this course repository.

## Pre-commit protection

The versioned pre-commit hook rejects a student commit when:

- the current branch is not exactly `mct.student`, or
- any staged path is outside `<mct.student>/`.

The path scan disables rename detection, so moving a protected file into the
student folder is seen as a forbidden deletion plus an allowed addition.

`git add -A` is therefore fine: the hook validates the staged result at commit
time.

## Beginning of a lesson: `git upmaster`

Students run:

```bash
git upmaster
```

`upmaster` deliberately requires a clean worktree and does **not** autostash.
It then:

1. verifies `mct.student`, branch and upstream,
2. fetches `origin --prune`,
3. validates that student-only commits change only `<student>/**`,
4. rebases local work onto `origin/<student>` (two-machine case),
5. rebases the result onto `origin/master`,
6. validates the resulting student history again,
7. publishes with `git push --force-with-lease`,
8. refreshes the local VS Code protection.

If a conflict occurs, the generic recovery commands supplied by NixOS-Bunny
(`git current`, `git incoming`, `git abort-op`, `git reset-to-remote`, etc.) are
used by the teacher.

For a badly polluted student branch, the project also provides:

```bash
git repair-student [forgejo-login]
```

It aborts an in-progress operation, preserves the current student directory,
creates a local `rescue/...` branch, rebuilds the student branch on the current
`origin/master`, restores only the student's directory and republishes with
`--force-with-lease`. The interactive confirmation can be skipped deliberately
with `--yes` when speed matters in class.

## End of a lesson

The normal workflow is deliberately simple:

```bash
git add -A
git commit -m "Commit message"
git push
```

The VS Code Stage/Commit/Push UI can be used instead.

## Student branch bootstrap

Bunny provisioning imports a Git bundle of the teacher's local course repository
and configures Forgejo as `origin`. No Forgejo credentials are needed while the
image is built. Existing student branches are preserved; if a student branch
does not yet exist, it starts from the common `master`.

For a new student branch in a manual clone:

```bash
git switch -c huber master
```

`bash _config/setup.sh --student huber` then sets the local identity and creates
the empty `huber/` directory. Git
does not track empty directories, so there is no special "first student
commit". The first real file under `huber/` is checked by exactly the same
pre-commit rule as every later commit.

For a new student whose remote branch `origin/huber` does not yet exist, the
student publishes it under their own Forgejo identity with:

```bash
git pub
```

That first publish creates `origin/huber` and sets it as the upstream. Until
then, `git upmaster` is intentionally unavailable because it requires the
student's remote branch.

## Repository layout

```text
@REPO_NAME@/
├── _config/
│   ├── bin/
│   │   ├── check-student-history
│   │   ├── repair-student
│   │   └── upmaster
│   ├── hooks/
│   │   └── pre-commit
│   ├── gitconfig
│   ├── setup.sh
│   ├── settings.student.json.in
├── donner/
│   └── .gitkeep
├── .gitignore
├── Makefile
├── flake.nix
└── flake.lock
```

The previous Forgejo path-check Action is intentionally not present. Accidental
edits are stopped before the push by VS Code and the pre-commit hook. Server-side
protection of `master` will be configured by the later Forgejo bootstrap.
