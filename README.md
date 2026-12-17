# DEFENSIVE
Defensive actions and information security initiatives by an InfoSec professional
# Defensive Domain Hardening & External Attack Surface Study
**Case Study:** `mikemarkkula.com`  
**Author / Lead Researcher:** Luiz Fernando Rufino de Sena  
**Focus Area:** External Attack Surface Management (EASM), Brand Protection, Threat Intelligence, Email Authentication  
**Date:** December 2026  
**Standards Referenced:** NIST SP 800-177 (Trustworthy Email) | RFC 7489 (DMARC) | RFC 7208 (SPF) | DNSSEC  
**Status:** Non-Commercial / Educational / Defensive Hold (Strictly Not for Sale)

---

## 1. Executive Summary

This independent cybersecurity research document details the defensive registration and technical hardening of **`mikemarkkula.com`** — a domain corresponding to the exact full name of **Armas Clifford "Mike" Markkula Jr.**, one of the founding figures and early architects of **Apple Computer, Inc.** (investor of the foundational $250,000 seed capital in 1977, author of Apple's first business plan, and the company's second CEO from 1981 to 1983).

Because exact-match domains tied to iconic Silicon Valley founders carry disproportionate credibility on the open market, leaving them unregistered creates an attractive, low-cost attack vector for threat actors. This project demonstrates how proactive **Defensive Domain Registration** combined with strict **DNS and Email Authentication Hardening** drastically reduces the external attack surface against executive impersonation, spoofing, and Business Email Compromise (BEC).

---

## 2. Threat Model: Risks Identified

Prior to implementing defensive controls, an exact-match domain for a prominent historical technology executive exposed the broader ecosystem (partners, journalists, academic institutions, and the public) to four primary threat vectors:

1. **Business Email Compromise (BEC) & Spear-Phishing:** Threat actors registering the domain to configure live mail servers and transmit highly convincing spoofed emails originating from `@mikemarkkula.com`.
2. **Executive Impersonation / Digital Fraud:** Operating deceptive landing pages, fake investment pitches, or fraudulent correspondence impersonating a foundational Apple executive.
3. **Malicious Cybersquatting & Credential Harvesting:** Deploying phishing kits, crypto-drain scams, or malware delivery infrastructure under a high-trust personal brand name.
4. **Subdomain Takeover & Shadow Infrastructure:** Exploiting loose DNS zone records to attach unauthorized third-party cloud services under the domain namespace.

---

## 3. Defensive Architecture & Controls Implemented

To neutralize these vectors without operating any commercial services or collecting user data, the following technical controls were deployed and documented:

| Security Control | Deployed Configuration | Technical Effect |
| :--- | :--- | :--- |
| **DMARC Policy** | `p=reject` | Instructs receiving mail transfer agents (MTAs) worldwide to **hard-reject** any unauthorized email claiming origin from `@mikemarkkula.com`. |
| **SPF Record** | `v=spf1 -all` | Explicitly declares that **zero** IP addresses or mail servers are authorized to send mail on behalf of the domain. |
| **Mail Routing (MX)** | Disabled / Null-MX | Eliminates active email infrastructure, preventing interception or unintended mail exchange. |
| **DNSSEC** | `ENABLED` | Cryptographically signs DNS responses to prevent cache poisoning and man-in-the-middle (MitM) DNS hijacking. |
| **Web Layer Exposure** | Zero-Dependency Static HTML | No backend database, no contact forms, no third-party CDNs, no cookies, and no external trackers — minimizing client-side and server-side attack surfaces. |
| **Integrity Verification** | Native Web Crypto API (`SHA-256`) | Computes and displays a real-time SHA-256 cryptographic hash of the canonical header content directly in the browser. |

---

## 4. Risk Reduction Assessment

| Threat Vector | Pre-Hardening Exposure | Post-Hardening Status | Residual Risk Assessment |
| :--- | :--- | :--- | :--- |
| **Direct Email Spoofing (`@mikemarkkula.com`)** | **Critical** (Unrestricted registration & MX setup) | **Mitigated / Neutralized** (`SPF -all` + `DMARC p=reject`) | **Minimal** — Only affects legacy mail servers that ignore DMARC/SPF. |
| **BEC via Exact-Match Domain** | **High** | **Mitigated / Neutralized** (Email infrastructure disabled) | **Minimal** — Outbound impersonation from this exact domain is blocked at the DNS layer. |
| **Malicious Site Hosting / Phishing** | **High** (Open market availability) | **Eliminated on this namespace** (Locked under defensive hold) | **Low** — Attackers must resort to less-credible typosquatting variations (e.g., missing letters or alternative TLDs). |
| **DNS Cache Poisoning / Spoofing** | **Medium** | **Mitigated** (`DNSSEC ENABLED`) | **Low** — Validating resolvers verify cryptographic authenticity of DNS records. |

---

## 5. Evidence & Verification Checklist (To Attach)

To complete this dossier as an auditable portfolio artifact, attach screenshots or terminal outputs from the following checks:

- [ ] `dig TXT _dmarc.mikemarkkula.com +short` (Confirming `p=reject`)
- [ ] `dig TXT mikemarkkula.com +short` (Confirming `v=spf1 -all`)
- [ ] `dig MX mikemarkkula.com +short` (Confirming disabled / null mail routing)
- [ ] `dig DNSKEY mikemarkkula.com +short` or DNSSEC analyzer confirmation
- [ ] Timestamped Web Archive snapshot or Git commit hash of `index.html`

---

## 6. Ethical & Legal Statement

This case study is conducted strictly in good faith for educational, historical preservation, and cybersecurity research purposes.

* **Non-Commercial Hold:** The domain contains zero advertisements, zero lead-capture forms, and is **strictly not for sale**.
* **No Affiliation:** The author (**Luiz Fernando Rufino de Sena**) claims no affiliation, endorsement, or representation of Armas Clifford "Mike" Markkula Jr., Apple Inc., or Santa Clara University.
* **Cooperative Stewardship:** Should the rightful rights holder or authorized representatives formally request the domain, the author commits to facilitating a good-faith, cooperative transfer.

---

**Document Author:** Luiz Fernando Rufino de Sena  
**Domain:** Information Security | EASM | Threat Intelligence  
**Integrity Note:** Version-controlled via Git commit history for verifiable timestamped proof of authorship.
