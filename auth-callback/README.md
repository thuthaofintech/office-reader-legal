# Auth Callback (`officereader://auth-callback`)

Static handoff and password-recovery page for Supabase authentication callbacks:

- Deployed statically under `domain/auth-callback/` alongside the Legal & Support Portal.
- English-first (`lang="en"`) for international users, with automatic Vietnamese (`vi`) localization when `navigator.language` starts with `vi`.
- **Password Recovery (`type=recovery`):** Handles Supabase password reset directly on the page (supports both implicit `#access_token` fragments and PKCE `?code` / `?token_hash` query params) via pinned `@supabase/supabase-js@2.58.0` with SRI and `persistSession: false`.
- **Email Verification Handoff:** Preserves allowlisted query (`code`, `token_hash`, `type`) and fragment parameters when redirecting Android devices back to `officereader://auth-callback`, strips sensitive tokens from browser history immediately via `history.replaceState`, and maps known Supabase error codes to safe localized messages.
