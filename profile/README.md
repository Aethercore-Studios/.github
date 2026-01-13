# Aethercore Studios

Aethercore Studios builds standalone-capable minigame mods for a voxel-style game ecosystem (Hytale-targeted).

## Development standards
- Trunk-based development on `main` (always green).
- Short-lived branches for features and fixes.
- Mandatory tests for logic changes.

## Contribution
Contributions are welcome.

- Write clear, descriptive commit messages
- Prefer:
  - Add [insert name] upgrade system
  - Fix meta reward cap validation
  - Refactor event schema for boss drops

- Avoid vague messages like:
  - "fix stuff"
  - "wip"
  - "changes"

- Keep PRs small and scoped.
- Add/adjust tests for behavior changes.
- Keep code comments in English and production-ready.

Use the project style:

```
<Area>: <summary>
Blank line
Bullet list of changes
```

Example:

```
Wildgrowth: add deterministic growth progression skeleton

- Introduce run engine with seeded RNG
- Add upgrade cost validation and progression tests
- Emit run lifecycle events via EventBus
```

Repository-specific rules live in each repo’s `CONTRIBUTING.md`.

## Licensing
Public repositories may be released under different licenses depending on the module.
Check each repository’s `LICENSE` for exact terms and integration restrictions.

## Contact
Use GitHub Issues/Discussions on the relevant repository for technical topics and contributions.