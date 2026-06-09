# CTG Lock Screen — CDN scaffolds

Three static HTML pages served at `LOCK_SCREEN_BASE_URL/<variant>`.  The
Operator (`C:\Projects\CTG_Operator\`) redirects PERMANENTLY_BANNED
accounts here via HTTP 302.  Variant is determined by
`ban_fault_attribution` per Operator architectural rule 6 — UNKNOWN
never implies blame.

| Variant URL | When the Operator serves it | Source file |
|---|---|---|
| `<BASE>/child-at-fault`     | Banned child + `ban_fault_attribution == CHILD` | `child-at-fault/index.html` |
| `<BASE>/child-not-at-fault` | Banned child + `ban_fault_attribution == ADULT` OR `UNKNOWN` | `child-not-at-fault/index.html` |
| `<BASE>/parent-banned`      | Banned PARENT / ADMIN account | `parent-banned/index.html` |

Per-variant directories with `index.html` so URLs are extension-less on
any standards-compliant CDN (GitHub Pages, Cloudflare Pages, S3+CloudFront).
The Operator's `get_lock_screen_url` constructs URLs without `.html`.

## Going-live deployment

These files MUST live on a CDN that is **architecturally separate from the
CTG stack**.  A banned actor must have no connection to any CTG process —
the entire point of the 302 is that the lock screen is a static asset,
not a CTG route.

Recommended deploy:
1. Upload `*.html` to a CDN bucket (Cloudflare R2, AWS S3 + CloudFront,
   etc.).
2. Set `LOCK_SCREEN_BASE_URL=https://<cdn-host>/locked` in
   `C:\Projects\CTG_SecondBrain\.env`.
3. `start_ctg_servers.ps1` propagates the URL to the Operator.

## v1 wording

Each file is a placeholder.  Real design + copy review pending:
- Child voice review (no shame language, no formal jargon)
- Legal review (regional notification requirements)
- Accessibility review (screen reader, alt text, font sizes)

The placeholders prioritise **never implying blame on the child** when
attribution is uncertain (rule 6).  Wording leans toward "your account
has been closed" + a contact path, not "you did something wrong."
