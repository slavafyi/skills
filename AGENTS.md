# Agent rules

This repository may contain multiple skill plugins. Do not assume there is only
one plugin or one global skill source.

When editing a plugin:

- keep changes inside `plugins/<plugin>/` unless root marketplace metadata needs
  an update;
- keep public `SKILL.md` files concise and responsible for one thing;
- put detailed procedures, templates, and checklists in the skill's
  `references/` directory;
- keep skills harness-agnostic, portable, and safe to use across coding agents;
- make frontmatter `name` match the skill directory exactly;
- do not add secrets, credentials, personal tokens, or machine-specific paths.

## Plugin metadata

Keep `description` in both manifests identical to OpenAI's `shortDescription`.
Change these summaries only when the plugin's purpose changes.

When adding, removing, or changing a skill, review `longDescription` and
`capabilities` in `extensions["com.openai"].interface`. Update them to reflect
any changes to what the plugin does.

## Versioning

Bump each changed plugin once per PR. Calculate the version from the PR's base
branch and keep it in sync across all manifests.

- When adding or removing skills, bump the minor version and reset the patch
  version to zero.
- Otherwise, bump the patch version for fixes, refinements, and changes to
  metadata or documentation.
