# Coding Style

Language-agnostic style baseline. Language-specific rules, if added later, extend this.

## Core Principles

- **KISS** - prefer the simplest solution that actually works. Clarity over cleverness.
- **DRY** - extract repeated logic once the repetition is real, not speculative.
- **YAGNI** - don't build abstractions before they're needed.

## Immutability

Prefer creating new values over mutating existing ones. Immutable data prevents hidden
side effects and makes code easier to reason about. Apply pragmatically; follow your
language's idioms.

## File & Function Organization

- Many small, focused files beat a few large ones; high cohesion, low coupling.
- Typical file: 200-500 lines; ~800 max before splitting.
- Functions stay small (aim < 50 lines) with a single clear responsibility.
- Organize by feature/domain, not by file type.

## Naming

- Descriptive names over short/cryptic ones.
- Booleans read as questions: `is`, `has`, `should`, `can`.
- Constants: `UPPER_SNAKE_CASE`. Types/classes: `PascalCase`. Otherwise follow the
  language's standard convention.

## Error Handling

- Handle errors explicitly; never silently swallow them.
- User-facing messages should be clear; log detailed context internally.
- Fail fast with a clear message rather than continuing in a bad state.

## Input Validation (basic hygiene)

- Validate input at system boundaries before processing it.
- Don't blindly trust external data (API responses, files, user input).
- Never hardcode secrets (API keys, passwords, tokens); use env vars or config.

## Code Smells to Avoid

- **Deep nesting** - use early returns once conditionals start stacking (> ~4 levels).
- **Magic numbers** - name meaningful thresholds, delays, and limits.
- **Long functions** - split into focused pieces.

## Checklist (before marking work complete)

- [ ] Readable and well-named
- [ ] Functions small, files focused
- [ ] No deep nesting
- [ ] Errors handled explicitly
- [ ] No hardcoded secrets or magic values
