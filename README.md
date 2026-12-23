# agent-rules-release

Release rules: publishing, update delivery, rollback and operations.

## Install

```bash
git submodule add git@github.com:UiloOrg/agent-rules-release.git docs/agents/release
```

Use the public parent repository `UiloOrg/agent-rules` to mount all themes at once.
Rules are discovered by their frontmatter `description`; validation is run by the parent workspace.

## Contributing

- Keep rule files focused and each file below 25 KB.
- Every rule requires Skill frontmatter: `name` and `description`.
- Do not include credentials, internal infrastructure, private quotas or unreleased product parameters.
