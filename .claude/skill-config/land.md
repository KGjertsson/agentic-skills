# `land` config: agentic-skills

Read by the `land` skill. Everything here applies only to this repository.

## Checks before every push

Nothing to run: the repository holds skill text only. Re-read the diff, and check that every path, skill name and
config file a skill refers to still exists under that name.

## Automated PR reviewers

None.

## Review rules

- A skill stays project-agnostic: anything repository-specific belongs in that repository's
  `.claude/skill-config/<skill>.md`, not in the skill.
- Renaming a skill also renames its config file in every repository that has one, and its link in `~/.claude/skills`
  (README).

## Merge

No CI on this repository: `gh pr checks` reports none. Merge method: squash.

## After merge

`git pull` in the main clone, so the linked skills in `~/.claude/skills` (junctions on Windows, symlinks in WSL) serve
the merged version.
