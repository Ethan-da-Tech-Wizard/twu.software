<!-- ==============================================================================
# Program: README.md
# Programmer: Ethan-da-Tech-Wizard
# Last Modified: November 21, 2026
# Purpose: Primary architecture overview, operational guide, security posture,
#          and automated test suite documentation for twu.software.
============================================================================== -->

# TWU LLC — Production Web Showcase & Public Portal

> The official public-facing web portal for **Tech Wizards United (TWU LLC)**, hosted at [twu.software](https://twu.software). Built with zero runtime frameworks, strict Content-Security-Policy isolation, automated claims fact-checking, and responsive high-performance canvas visualizers.

---

## 1. Architectural Philosophy

The site is engineered around four core operational principles:

1. **Zero External Dependencies**: All stylesheets and scripts are 100% self-contained within this repository. No external CDNs, third-party analytics trackers, remote fonts, or unverified JavaScript execution.
2. **Defensive Security & Strict CSP**: Enforces a strict `Content-Security-Policy` via `<meta>` headers (`default-src 'self'`). Includes anti-clickjacking and frame-busting defenses via `assets/frame-guard.js`.
3. **Verifiable Claims & Automated Fact-Checking**: Every factual and technical statement published on the site is cataloged in `claims.json` and rendered transparently with audit receipts on `fact-check.html`.
4. **Accessible & Responsive Performance**: High-fidelity interactive constellation starfield canvas (`assets/site.js`) with keyboard accessibility (`skip to main content`), WCAG 2.1 contrast compliance, and full mobile responsiveness.

---

## 2. Directory & File Inventory

```
twu.software/
├── .well-known/                  # Standard security and discovery protocols
├── assets/                       # Self-contained visual assets, stylesheets, scripts
│   ├── frame-guard.js            # Anti-framing defense executed in head
│   ├── og.jpg                    # Open Graph / social media banner
│   └── site.js                   # Deferred canvas animation, services selector, UI logic
├── tests/                        # Automated headless Node.js test suite
│   ├── extract.js                # AST claim parser and attribute scanner
│   ├── test_header_counts.js     # Verification for particle engine parameters
│   ├── test_licensing_header.js  # Licensing and metadata header validation
│   └── test_project3d.js         # 3D canvas projection coordinate math tests
├── 404.html                      # Branded static 404 error page
├── CNAME                         # Custom apex domain routing: twu.software
├── TWU_LLC_Capability_Statement.pdf # Official enterprise capability statement
├── ai.txt                        # AI data-mining and crawler opt-out manifest
├── capability.html               # Enterprise capabilities and technical stack audit
├── claims.json                   # Machine-readable registry of verified corporate claims
├── fact-check.html               # Transparent claims verification audit log
├── index.html                    # Primary portal homepage & technology showcase
├── licensing.html                # Software licensing terms, IP rights, and contact info
├── robots.txt                    # Search crawler indexation rules
├── security-policy.html          # Responsible disclosure, bug bounty, and threat model
└── sitemap.xml                   # XML sitemap for search engine indexation
```

---

## 3. Automated Test Suite

The test suite runs headlessly using standard Node.js without requiring external npm packages:

```bash
# Run all automated validation tests
node tests/test_header_counts.js
node tests/test_licensing_header.js
node tests/test_project3d.js
```

### Test Scope:
- **`test_header_counts.js`**: Validates that particle simulation bounds (constellation count, particle limits) match memory and rendering safety limits.
- **`test_licensing_header.js`**: Ensures all HTML files and public pages maintain standard copyright notices and correct canonical URLs.
- **`test_project3d.js`**: Verifies perspective projection math for the three-dimensional interactive starfield.

---

## 4. Local Development & Preview

Because the site uses standard vanilla web standards, it can be tested locally using any lightweight HTTP server:

```bash
# Python 3 built-in static server
python3 -m http.server 8080

# Open in browser:
# http://127.0.0.1:8080/
```

---

## 5. Security & Responsible Disclosure

TWU LLC maintains a defense-in-depth posture:
- **Frame Guard**: The site cannot be embedded inside external `<iframe>` tags (preventing UI redressing and clickjacking).
- **Form Actions**: Disabled (`form-action 'none'`) to prevent unauthorized cross-origin postbacks.
- **Security Contact**: Refer to [security-policy.html](security-policy.html) for reporting procedures and vulnerability handling guidelines.

---

## 6. License & Attribution

- **Original Site Code**: © 2026 Tech Wizards United LLC. All rights reserved.
- **Terms & Licensing**: Detailed at [licensing.html](licensing.html).
