# Agent guidelines

## Commits

Every commit subject starts with a gitmoji shortcode, one space, and the
message in English:

```
:sparkles: Add a drawer mode to the navbar
```

- The emoji is the shortcode (`:sparkles:`), never the Unicode glyph, and it
  names the kind of change the commit publishes, chosen from the table below.
- The message is an imperative sentence in English, capitalized, with no
  trailing period and no `feat:` or `fix:` prefix: the emoji already says
  what kind of change it is.
- A commit that also releases a version ends with that version in
  parentheses: `:sparkles: Align the API with react-forms (22.4.0)`.
- The body, when there is one, is a short prose paragraph that explains why
  the change was needed and what it fixes. Trailers go last.

| Emoji | Use it for |
| --- | --- |
| `:sparkles:` | A new feature or API |
| `:bug:` | A bug fix |
| `:ambulance:` | A critical hotfix |
| `:boom:` | A breaking change |
| `:recycle:` | A refactor that keeps the behaviour |
| `:zap:` | A performance improvement |
| `:lipstick:` | Styles, tokens and visual changes |
| `:wheelchair:` | Accessibility |
| `:label:` | Types only |
| `:art:` | Formatting and code structure |
| `:fire:` | Removing code, files or dependencies |
| `:truck:` | Moving or renaming files |
| `:white_check_mark:` | Tests |
| `:memo:` | Documentation: readme, AGENTS.md, package metadata |
| `:wrench:` | Configuration: tsconfig, eslint, rollup, scripts |
| `:package:` | Packaging: externals, the files list, the tarball |
| `:arrow_up:` | Dependency upgrades and lockfile refreshes |
| `:pushpin:` | Pinning a dependency to a version |
| `:lock:` | Security: advisories, install scripts |
| `:bookmark:` | A version bump with nothing else in it |
| `:construction:` | Work in progress |
| `:tada:` | The first commit of a project |

## Branch

All work lands on `main`: commit there directly and push to `origin/main`.
Never create feature branches, worktrees or pull requests for this
repository; when a tool offers to branch first, decline and stay on `main`.

Commit, bump the version or push only when asked to: finishing a change does
not include closing it.
