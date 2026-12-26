# Onived Threat Feeds

Daily open threat intelligence snapshots published by **[Onived Threat Intelligence](https://onived.org)** — covering **Pre-KEV early warnings**, **Pre-NVD blind-spot alerts**, **multi-stage exploit chains**, and **Remote MCP configuration** for security engineers and AI agents.

> **Updated:** `2026-12-26` · **Canonical Portal:** https://onived.org · **Live Radar:** https://onived.org/radar/ · **CLI / GitHub Action:** [abhishekaryan23/onived-triage](https://github.com/abhishekaryan23/onived-triage)

---

## Live Telemetry Snapshot

| Metric | Count | Canonical Feed |
| --- | ---: | --- |
| Published CVE Advisories | **12,973** | [https://onived.org/critical/](https://onived.org/critical/) |
| Monitored Vulnerabilities | **13,922** | [https://onived.org/radar/](https://onived.org/radar/) |
| Pre-KEV Elevated Watchlist | **6** | [`feeds/pre_kev_watchlist.json`](feeds/pre_kev_watchlist.json) |
| Early Warning / Pre-NVD Alerts | **51** | [`feeds/early_warnings.json`](feeds/early_warnings.json) |
| Weaponized PoC Signals | **85** | [https://onived.org/radar/](https://onived.org/radar/) |
| Multi-Stage Exploit Chains | **250** | [`feeds/exploit_chains_top50.json`](feeds/exploit_chains_top50.json) |

---

## Top Pre-KEV Watchlist

Vulnerabilities exhibiting high exploitation signals (Nuclei templates, public PoCs, unauthenticated remote vectors, or EPSS momentum) prior to CISA KEV listing:

| CVE | CVSS | Pre-KEV Score | EPSS | Tier | Signals | Advisory |
| --- | ---: | ---: | ---: | --- | --- | --- |
| `CVE-2026-64854` | 9.8 | 70 | 1.1% | IMMINENT | Nuclei Scanner Template Live, Public PoC Available | [HTML](https://onived.org/cve/cve-2026-64854/) · [MD](https://onived.org/cve/cve-2026-64854.md) |
| `CVE-2026-137189` | 9.3 | 54 | 0.0% | ELEVATED | Public PoC Available, High-Momentum Weaponized PoC | [HTML](https://onived.org/cve/cve-2026-137189/) · [MD](https://onived.org/cve/cve-2026-137189.md) |
| `CVE-2026-154160` | 10.0 | 50 | 1.9% | ELEVATED | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-154160/) · [MD](https://onived.org/cve/cve-2026-154160.md) |
| `CVE-2026-145771` | 10.0 | 48 | 2.6% | ELEVATED | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-145771/) · [MD](https://onived.org/cve/cve-2026-145771.md) |
| `CVE-2026-159194` | 9.9 | 48 | 0.9% | ELEVATED | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-159194/) · [MD](https://onived.org/cve/cve-2026-159194.md) |
| `CVE-2026-140577` | 7.3 | 48 | 0.0% | ELEVATED | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-140577/) · [MD](https://onived.org/cve/cve-2026-140577.md) |
| `CVE-2026-145770` | 10.0 | 42 | 3.1% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-145770/) · [MD](https://onived.org/cve/cve-2026-145770.md) |
| `CVE-2026-155989` | 10.0 | 42 | 2.9% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-155989/) · [MD](https://onived.org/cve/cve-2026-155989.md) |
| `CVE-2026-155981` | 10.0 | 42 | 2.8% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-155981/) · [MD](https://onived.org/cve/cve-2026-155981.md) |
| `CVE-2026-151302` | 10.0 | 42 | 2.8% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-151302/) · [MD](https://onived.org/cve/cve-2026-151302.md) |
| `CVE-2026-149308` | 10.0 | 42 | 2.5% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-149308/) · [MD](https://onived.org/cve/cve-2026-149308.md) |
| `CVE-2026-153406` | 10.0 | 42 | 1.1% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-153406/) · [MD](https://onived.org/cve/cve-2026-153406.md) |
| `CVE-2026-156191` | 10.0 | 42 | 0.7% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-156191/) · [MD](https://onived.org/cve/cve-2026-156191.md) |
| `CVE-2026-156587` | 10.0 | 42 | 0.6% | WATCH | Public PoC Available, Unauthenticated Remote Network Vector | [HTML](https://onived.org/cve/cve-2026-156587/) · [MD](https://onived.org/cve/cve-2026-156587.md) |
| `CVE-2026-128050` | 9.8 | 42 | 0.0% | WATCH | Public PoC Available, High-Momentum Weaponized PoC | [HTML](https://onived.org/cve/cve-2026-128050/) · [MD](https://onived.org/cve/cve-2026-128050.md) |

Full machine-readable feed: [`feeds/pre_kev_watchlist.json`](feeds/pre_kev_watchlist.json) · [`feeds/pre_kev_watchlist.md`](feeds/pre_kev_watchlist.md)

---

## Top Multi-Stage Exploit Chains

High-feasibility attack paths linking initial perimeter compromise to internal takeover, with single-patch **cutoff remediation nodes**:

| Chain | Initial → Target | Risk | Score | Cutoff Remediation | Vendor Family |
| --- | --- | --- | ---: | --- | --- |
| `CHAIN-2026-111796-2026-138442` | `CVE-2026-111796` → `CVE-2026-138442` | HIGH | 0.67 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-131524` | `CVE-2026-111796` → `CVE-2026-131524` | HIGH | 0.67 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-146868` | `CVE-2026-111796` → `CVE-2026-146868` | HIGH | 0.58 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-159334` | `CVE-2026-111796` → `CVE-2026-159334` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-159443` | `CVE-2026-111796` → `CVE-2026-159443` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-102545` | `CVE-2026-111796` → `CVE-2026-102545` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-159152` | `CVE-2026-111796` → `CVE-2026-159152` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-102738` | `CVE-2026-111796` → `CVE-2026-102738` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-156912` | `CVE-2026-111796` → `CVE-2026-156912` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-156911` | `CVE-2026-111796` → `CVE-2026-156911` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-156901` | `CVE-2026-111796` → `CVE-2026-156901` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |
| `CHAIN-2026-111796-2026-156354` | `CVE-2026-111796` → `CVE-2026-156354` | HIGH | 0.55 | [`CVE-2026-111796`](https://onived.org/cve/cve-2026-111796/) | Enterprise Infrastructure |

Full top-50 feed: [`feeds/exploit_chains_top50.json`](feeds/exploit_chains_top50.json) · [`feeds/exploit_chains_top50.md`](feeds/exploit_chains_top50.md)

---

## Connect AI Agents via Remote MCP

Onived exposes a public, stateless Streamable HTTP MCP server ([`feeds/mcp_config.json`](feeds/mcp_config.json)):

```json
{
  "mcpServers": {
    "onived-threat-intel": {
      "url": "https://onived.org/mcp"
    }
  }
}
```

Tools: `lookup_cve`, `search_cves`, `get_threat_radar`, `get_exploit_chains`, `batch_triage_cves`.

- **Agent Directory (`llms.txt`):** https://onived.org/llms.txt
- **OpenAPI 3.1 Spec:** https://onived.org/openapi.json
- **MCP Discovery Manifest:** https://onived.org/.well-known/mcp.json
- **Zero-Dependency SBOM Triage CLI & GitHub Action:** https://github.com/abhishekaryan23/onived-triage

---

## Support Independent Security Research

If these daily feeds help protect your infrastructure or inform your agents, consider supporting ongoing research:

- **Buy Me a Coffee:** https://buymeacoffee.com/abhishekaryan23
- **Sponsorship & High-Volume Access:** https://onived.org/sponsor

Licensed under Apache-2.0 (`LICENSE`). Always verify patch status against vendor advisories.
