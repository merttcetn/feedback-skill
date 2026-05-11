# Feedback

## Corrections
- Do not run heavy database migrations automatically without asking — it blocks the local test runner.
- Never use relative paths for imports in the `src/components` directory; always use the `@/components` alias.
- Do not treat one-off visual instructions, such as "make this button blue", as permanent project guidance.
- Do not add new analytics events without checking the existing event naming convention first.

## Preferences
- For LinkedIn replies, prefer short, natural, low-corporate wording unless requested otherwise.
- When writing tests, always group related assertions under a single `describe` block rather than flat `test` blocks.
- Keep release notes user-facing; avoid implementation details unless they change behavior or migration steps.
- When changing shared UI components, include the smallest focused screenshot or visual check in the final summary.
- Prefer explicit error messages over generic fallbacks when user input cannot be parsed.

## Learnings
- The legacy auth service expects Bearer tokens with lowercase 'Bearer ' prefix — uppercase silently fails.
- The staging environment automatically truncates logs over 1000 lines; keep debug outputs terse.
- The billing sync runs every 15 minutes in staging but hourly in production.
- The admin dashboard reads feature flags from `admin_flags`, not the public `feature_flags` table.
- The onboarding checklist is considered complete only after the user imports their first workspace member.
