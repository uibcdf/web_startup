# Build & deploy — Startup Website (Services & Diffusion)

**Domain:** TBD  
**Publishing model (MVP):** static hosting (GitHub Pages or equivalent)

## Deployment principles
- Keep the site *portable*. No host-specific features are required for MVP.
- Prefer a CI build that outputs static assets and publishes them (branch or provider).

## When the domain exists
- Configure canonical `site` value in Astro to match the final domain.
- Ensure OpenGraph metadata uses the canonical domain.
- Set redirects if migrating hosts later.

## Social embeds guidance
- Treat embeds as optional. Pages must remain fully usable if embeds fail.
- Place timeline embeds below the fold and provide “Follow us” links as a fallback.
