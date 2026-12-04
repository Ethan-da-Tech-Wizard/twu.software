<p align="center">
  <a href="https://twu.software">
    <img src="docs/twu-software-banner.svg" alt="Tech Wizards United (TWU) — https://twu.software — Verified Systems, Security &amp; Local-First AI Engineering" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://twu.software"><img src="https://img.shields.io/badge/Live%20Site-twu.software-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Site: twu.software" /></a>
  <img src="https://img.shields.io/badge/Stack-Static%20HTML5-0ea5e9?style=for-the-badge&logo=html5&logoColor=white" alt="Static HTML5" />
  <img src="https://img.shields.io/badge/Privacy-Zero%20Trackers-10b981?style=for-the-badge" alt="Zero Trackers" />
  <a href="https://twu.software/fact-check.html"><img src="https://img.shields.io/badge/Audit-Verified%20Claims-22d3ee?style=for-the-badge" alt="Verified Claims" /></a>
</p>

---

## Overview

**`twu.software`** is the public website for **Tech Wizards United (TWU)** — focused on private software, verified systems engineering, security tooling, and local-first AI workflows.

### Why Static, Zero-Tracker & High-Contrast?

- **Pure Static HTML5:** Built with semantic HTML5, CSS, and vanilla JavaScript — no heavy framework bundle, no build step required, and fast cold loads anywhere.
- **Zero Trackers:** No analytics beacons, advertising pixels, cookies, or third-party telemetry scripts. Every page works offline-first and respects visitor privacy by default.
- **High-Contrast Accessibility:** Engineered with high-contrast dark surfaces, clear typographic hierarchy, and clean spacing to reduce eye strain and keep technical information immediately scannable.
- **Verified Claims:** Every factual statement published on the site is backed by a structured ledger in [`claims.json`](claims.json) and surfaced interactively on [`fact-check.html`](fact-check.html).

---

## Flagship Open-Source Projects

Explore public engineering work from **Tech Wizards United** on GitHub:

| Repository | Focus |
| :--- | :--- |
| [**`magi_pact`**](https://github.com/Ethan-da-Tech-Wizard/magi_pact) | Local-first multi-agent orchestration and structured consensus workflows |
| [**`ethan-cli-kit`**](https://github.com/Ethan-da-Tech-Wizard/ethan-cli-kit) | Developer productivity and systems-engineering CLI toolkit |
| [**`agent-guardrails`**](https://github.com/Ethan-da-Tech-Wizard/agent-guardrails) | Deterministic safety boundaries and policy enforcement for AI agents |
| [**`twu-wasm-engine`**](https://github.com/Ethan-da-Tech-Wizard/twu-wasm-engine) | Sandboxed WebAssembly execution engine for portable, verifiable compute |
| [**`yara-threat-defense-engine`**](https://github.com/Ethan-da-Tech-Wizard/yara-threat-defense-engine) | YARA-powered threat detection and defensive scanning engine |

More repositories: [github.com/Ethan-da-Tech-Wizard](https://github.com/Ethan-da-Tech-Wizard)

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `index.html` | Main landing page (hero, SAM.gov readiness, proof of work, capabilities, offline-first architecture, verified receipts) |
| `capability.html` | Web capability statement (paired with `TWU_LLC_Capability_Statement.pdf`) |
| `fact-check.html` | Interactive claim verification page backed by `claims.json` and `assets/factcheck.js` |
| `claims.json` | Machine-readable registry of verified site claims |
| `security-policy.html` | Public security policy (paired with `SECURITY.md` and `.well-known/security.txt`) |
| `licensing.html` | Licensing and automated-access notice (paired with `ai.txt` and `.well-known/tdmrep.json`) |
| `assets/` | Client scripts (`site.js`, `factcheck.js`, `frame-guard.js`) and vector graphics (`twu-logo.svg`, `architecture-schematic.svg`) |
| `docs/` | Repository documentation and showcase assets (`twu-software-banner.svg`) |
| `tests/` | Zero-dependency Node.js regression tests |

---

## Local Preview & Tests

### Local Preview

Serve the static site locally with Python or any static file server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### Run Automated Tests

All tests use standard Node.js with zero external dependencies:

```bash
node tests/test_header_counts.js
node tests/test_licensing_header.js
node tests/test_project3d.js
```

Or run the full suite in one command:

```bash
for t in tests/test_*.js; do node "$t"; done
```

---

## Security & Contact

- **Security vulnerabilities:** Report privately via [GitHub Security Advisories](https://github.com/Ethan-da-Tech-Wizard/twu.software/security/advisories/new) (see [`SECURITY.md`](SECURITY.md)).
- **General inquiries & bug reports:** Open an issue in [GitHub Issues](https://github.com/Ethan-da-Tech-Wizard/twu.software/issues).
