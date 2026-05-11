# Feedback

## Corrections
- Do not run heavy database migrations automatically without asking — it blocks the local test runner.
- Never use relative paths for imports in the `src/components` directory; always use the `@/components` alias.

## Preferences
- For LinkedIn replies, prefer short, natural, low-corporate wording unless requested otherwise.
- When writing tests, always group related assertions under a single `describe` block rather than flat `test` blocks.

## Learnings
- The legacy auth service expects Bearer tokens with lowercase 'Bearer ' prefix — uppercase silently fails.
- The staging environment automatically truncates logs over 1000 lines; keep debug outputs terse.
