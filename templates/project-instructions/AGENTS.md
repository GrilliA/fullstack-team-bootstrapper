# Working in {{NAME}}

<!-- Draft prepared by the team bootstrapper from a read-only scan. Lines marked TODO are
     questions for the project owner: answer or delete them before relying on this file. -->

## Project boundaries

{{STACK}}
- TODO: what this repository owns and what belongs to other services or teams (databases, APIs, shared infrastructure).
- TODO: public contracts that must not change without an explicit plan (external API clients, published packages, roles and permissions).

## Local development

{{COMMANDS}}
- TODO: how to start the app and the services it needs, and which of them are shared rather than disposable.

## Task-specific references

{{REFERENCES}}
- TODO: coding guidelines per language or area, and where new documentation should go.

## Validation and completion

- Run the smallest meaningful check for the change and avoid duplicate full runs.
- A static check (lint, typecheck, syntax) does not prove behavior: say what was verified and what was not.
- Finish the requested scope and report what remains unverified.
- TODO: test runner, where tests live, and whether tests may be written or run without asking.

## Changes and secrets

- Preserve unrelated work in the checkout.
- Commits, pushes, deployments, shared-service mutations and production data changes need explicit scope from the user.
- Ask before creating a branch or a worktree.
- Never print credentials or commit plaintext secrets.
- TODO: how secrets are stored in this repository and which generated files must not be committed.

## Lessons

<!-- Add one line per correction that should not be repeated: "When <situation>, <what to do>." -->
