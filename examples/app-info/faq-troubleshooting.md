---
title: Snippet Vault — FAQ & Troubleshooting
status: verified
source: [README.md, GitHub Issues]
last-reviewed: 2026-07-01
---

# FAQ & Troubleshooting

Common questions and known issues.

## Q1: Can I access Snippet Vault from another machine on my network?

**Yes.** By default the server binds to `localhost:3000`. To expose it on your LAN, set the
`HOST` environment variable to `0.0.0.0`:

```bash
HOST=0.0.0.0 npm start
```

Then access it via your machine's LAN IP (e.g. `http://192.168.1.10:3000`). There is no
authentication, so only do this on a trusted network.

## Q2: I searched for a keyword I know is in a snippet but got no results.

Full-text search was added in **v0.2**. If you are on v0.1, search only covers snippet titles.
Upgrade to v0.2 and search will include the body and description fields.

## Q3: The Copy button does nothing in my browser.

The Clipboard API requires a **secure context** (HTTPS or `localhost`). If you are accessing
Snippet Vault over plain HTTP on a LAN IP, the browser will block clipboard writes. Options:

1. Access via `localhost` if on the same machine.
2. Put Snippet Vault behind a reverse proxy with a TLS certificate.
3. The app falls back to `document.execCommand('copy')` if Clipboard API is unavailable, but
   some browsers have removed this fallback — upgrade to option 1 or 2 for reliability.

## Related Documents

- [Features](features.md)
- [Deployment](deployment.md)
- [Configuration](configuration.md)
