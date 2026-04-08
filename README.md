# Git Commit Guide

## Basic Format

```
<type>: <description>
```

Or with optional scope:
```
<type>(scope): <description>
```

## Commit Types

| Type | When to Use | Example |
|------|-------------|---------|
| `feat` | New feature | `feat: add user login` |
| `fix` | Bug fix | `fix: resolve crash on startup` |
| `docs` | Documentation only | `docs: update README` |
| `style` | Formatting, semicolons, etc. | `style: fix indentation` |
| `refactor` | Refactoring code | `refactor: simplify validation` |
| `test` | Adding tests | `test: add login tests` |
| `chore` | Maintenance, dependencies | `chore: update packages` |

## Breaking Changes

Add `!` after the type to indicate breaking changes:

```
feat!: change API response format
fix!: remove deprecated endpoint
```

Or use `BREAKING CHANGE:` in the footer.

## Quick Rules

✅ **DO:**
- Use imperative mood: `add feature` not `added feature`
- Keep it short (under 50 characters)
- Be specific: `fix login crash` not `fix bug`

❌ **DON'T:**
- `update stuff`, `wip`, `fix bug` (too vague)
- Add periods at the end
- Mix unrelated changes in one commit

## Examples

```
feat: add password reset
fix: resolve login crash
fix!: remove support for Node 12
docs: update installation guide
refactor(auth): simplify token validation
chore: update dependencies
```

## Optional: Add More Details

For complex changes, add a body:

```
fix: prevent duplicate user accounts

Check email uniqueness before creating account.
Adds database constraint and validation.

Fixes #123
```

