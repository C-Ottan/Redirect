# Redirect (gate pages)

Static HTML pages for the RAVAGER lure gate. Hosted on their own domain
(a second VPS with nginx, or a cPanel host) -- never on the phish host.

## Layout

| Path | Page |
|---|---|
| `g1/index.html` | security-check gate ("Verify you are human") |
| `g2/rfq.html` | OneDrive / RFQ sharing-link verify + prefill form |
| `g3/index.html` | sharing-link verify form (no prefill) |

Each page carries its own background image next to its HTML (`g2/bg2.png`).

## How a gate page is used

Paste the hosted page URL into the panel's Lure -> **Redirect URL** field:

```
https://<gate-domain>/g1/
```

`gateLink` appends `?l=<lure-id>&h=<phish-host>`; the page reads `l` and `h`
from its URL, proves the visitor is a human (PoW + telemetry), posts to
`https://<h>/__hc`, and redirects to the one-time token URL on the phish host.
`PHISH_HOST` and `DECOY_URL` inside each page are only fallbacks for links
that carry no `h=` or for a failed verification.

## Deploy

Upload the contents to the web root of the gate domain (or into a `gate/`
folder). No build step, no JavaScript dependencies beyond the page itself.
