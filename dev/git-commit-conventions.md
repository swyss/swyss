# Extended Commit Conventions

Based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), with additional types for configuration and code cleanup.

## Format

```text
<type>(<scope>): <description>

[optional body]

[optional footer]
```

- **Type**: the kind of change (see below)
- **Scope** (optional): the affected component or file
- **Description**: a brief summary of the change

## Types

| Type | Emoji (optional) | Use for | Example |
| --- | --- | --- | --- |
| `feat` | ✨ | New features | `feat(auth): add password reset` |
| `fix` | 🐛 | Bug fixes | `fix(api): handle empty response` |
| `docs` | 📝 | Documentation only | `docs(readme): update installation instructions` |
| `style` | | Formatting, no change in logic | `style(ui): apply code formatting to CSS files` |
| `refactor` | | Restructuring without new features or fixes | `refactor(core): split up parser module` |
| `clean` | 🧹 | Removing unused code, small cleanups | `clean(core): remove unused functions from utils` |
| `perf` | 🚀 | Performance improvements | `perf(db): add index for user lookup` |
| `test` | | Adding or correcting tests | `test(auth): add unit tests for user authentication` |
| `build` | | Build process and external dependencies | `build(deps): update dependencies to latest versions` |
| `ci` | | CI configuration and scripts | `ci: add linter to pipeline` |
| `config` | | Other configuration, such as `.env` files | `config(app): change default log level` |
| `chore` | | Routine tasks that fit no other type | `chore: update copyright year` |

## Semantic versioning

| Commit | Version bump |
| --- | --- |
| `fix` | Patch |
| `feat` | Minor |
| `!` after the type or scope, or a `BREAKING CHANGE:` footer | Major |

Release notes can be generated from commit messages that follow these types.

## Tools

- [commitlint](https://commitlint.js.org/) checks commit messages. The custom types `clean` and `config` must be added to its `type-enum` rule.
- [Husky](https://typicode.github.io/husky/) runs checks like this through Git hooks.
