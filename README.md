# DNS blocklists

Small, category-based DNS blocklists in hosts format. One file per category, so each category can be enabled or disabled independently in whatever consumes it.

| File | Blocks |
|------|--------|
| `youtube.txt` | YouTube: site, player assets, video CDN, shorteners |
| `social.txt` | Social networks: Facebook, Instagram, TikTok, X/Twitter, Reddit, Snapchat, Pinterest, LinkedIn |
| `games.txt` | Casual/browser game portals and Roblox |

Entries are `0.0.0.0 <domain>` lines. In the common DNS blockers an entry blocks the domain and all of its subdomains, so one line per registrable domain is enough.

## Use

Add a list's raw URL as a blocklist/filter in your DNS blocker, for example:

```
https://raw.githubusercontent.com/teatreetech/dns-blocklists/main/youtube.txt
```

Works with any blocker that accepts hosts-format lists: AdGuard Home, Pi-hole, OpenWrt adblock-fast/adblock, Blocky, Technitium DNS, pfBlockerNG.

## Notes

- DNS blocking only affects devices that use the blocking resolver for DNS. Devices or browsers with hardcoded external DNS or encrypted DNS (DoH/DoT) can bypass it; point clients at the blocking resolver and block or redirect outbound port 53/853 accordingly.
- To add or remove a domain, edit the relevant file: one domain per line, keep the `0.0.0.0 <domain>` form.
- Chat/messaging platforms (for example Discord, WhatsApp, Messenger) are deliberately not in `social.txt`; add them there if blocking them is wanted.
