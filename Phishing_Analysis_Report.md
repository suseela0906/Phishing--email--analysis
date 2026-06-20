# Phishing Email Analysis Report

## Objective
To analyze suspicious emails, identify signs of phishing using header
analysis and content inspection, and document Indicators of Compromise (IOCs).

---

## Email 1: Fake Bank Alert (HDFC Bank)

### Red Flags Found
| Check | Observation | Why It's Suspicious |
|---|---|---|
| Sender Domain | `hdfc-secure-verify.com` | Real HDFC domain is `hdfcbank.com`. This is a lookalike domain. |
| Reply-To | `support@hdfc-verify-team.net` | Different domain than sender — mismatch is a red flag. |
| Received Header | Originates from `mail.suspicious-host.ru` | Real bank emails don't route through random `.ru` mail servers. |
| Urgency Language | "Suspended in 24 hours" | Classic pressure tactic to stop the victim from thinking clearly. |
| Embedded Link | `hdfc-bank-verify.secure-login-update.com` | Not the bank's real domain — a fake login page designed to steal credentials. |
| Generic Greeting | "Dear Valued Customer" | Real banks usually address you by name. |

### Indicators of Compromise (IOCs)
- Malicious domain: `hdfc-secure-verify.com`
- Malicious domain: `secure-login-update.com`
- Suspicious sending IP: `185.220.101.45`

### Verdict: **PHISHING** — Credential harvesting attempt impersonating a bank.

---

## Email 2: Fake Job Offer (Job Mela Result)

### Red Flags Found
| Check | Observation | Why It's Suspicious |
|---|---|---|
| Sender Domain | `jobmela-results2026.com` | Not an official/verifiable recruiter domain. |
| Payment Request | Asks for Rs. 2,999 "registration fee" | Legitimate employers never ask candidates to pay to confirm a job. |
| Urgency Language | "Cancelled in 12 hours" | Pressure to make victim act fast without verifying. |
| Reply-To Mismatch | `payments@jobmela-results2026.com` | A payments-only reply address for an "HR" email is unusual. |
| Unverified Sending IP | `103.211.xx.xx (unverified)` | No legitimate corporate mail authentication. |

### Indicators of Compromise (IOCs)
- Malicious domain: `jobmela-results2026.com`
- Payment link: `jobmela-results2026.com/pay-now`

### Verdict: **PHISHING** — Fee-based job scam targeting job seekers.

---

## Email 3: Spear Phishing - Fake University IT Helpdesk

This one is harder to spot — it impersonates a real organization (university)
with a believable internal-sounding request.

### Red Flags Found
| Check | Observation | Why It's Suspicious |
|---|---|---|
| Sender Domain | `krishnauniversty-edu.com` | Misspelled! Real domain is `krishnauniversity.edu` — notice "universty" missing an "i". This is a **typosquatting / homoglyph attack**. |
| Received Header | Routed via `smtp-relay-09.mailrouteserv.net`, originating IP `41.203.66.18` | Not part of the university's real mail infrastructure — third-party relay. |
| Embedded Link | `mail-krishnauniversity-edu.account-verify.io` | The real university name is just a subdomain prefix on a completely different root domain (`account-verify.io`). Classic credential phishing trick. |
| Credential Request | "Use your existing university email and password" | Legitimate IT teams never ask you to enter your password on a third-party "verification" link. |
| Urgency + Fear | "Disabled within 48 hours", "LMS and exam portal suspended" | Targets students' fear of losing exam access — strong social engineering. |

### IOCs
- Spoofed/typosquatted domain: `krishnauniversty-edu.com`
- Phishing landing domain: `account-verify.io`
- Suspicious relay IP: `41.203.66.18`

### Verdict: **PHISHING (Spear Phishing)** — Credential harvesting targeting university accounts via typosquatted domain.

---

## Email 4: Business Email Compromise (BEC) - Fake Finance Director

This is a more advanced, targeted scam style often used against employees in finance/accounts roles.

### Red Flags Found
| Check | Observation | Why It's Suspicious |
|---|---|---|
| Sender Domain | `yourcompany-corp.com` | Lookalike of the real company domain (`yourcompany.com`) — note the added "-corp". |
| Reply-To Mismatch | `rameshk.finance@outlook-mail-secure.com` | Reply-To goes to a free/unofficial domain, NOT the company domain — biggest red flag in BEC scams. |
| Mailer Header | `X-Mailer: PHPMailer 6.1 (custom relay)` | Real corporate email rarely shows a custom PHP mail script — suggests an automated spoofed send. |
| Urgency + Authority | "Director," "today," "avoid penalty" | Impersonates authority + urgency so the employee acts without verifying. |
| Secrecy Request | "Keep this between us... confidential" | Classic BEC tactic — discourages the victim from double-checking with a colleague or the real director. |
| Unusual Request | Wire transfer to an unfamiliar account, with PO "to follow later" | Real finance processes require POs/approvals BEFORE payment, not after. |

### IOCs
- Spoofed domain: `yourcompany-corp.com`
- Suspicious reply domain: `outlook-mail-secure.com`
- Suspicious relay: `freehostsmtp.net`

### Verdict: **PHISHING (Business Email Compromise)** — CEO/Director fraud attempting to trigger an unauthorized wire transfer.

---

## Methodology Used
1. **Header Analysis** — checked `From`, `Reply-To`, `Return-Path`, and `Received` fields for domain mismatches and suspicious routing.
2. **OSINT Lookup** — (in a real case) would check sender domain age/reputation via WHOIS or VirusTotal.
3. **Content/Link Inspection** — examined embedded URLs for lookalike domains instead of clicking them.
4. **Social Engineering Pattern Recognition** — identified urgency, fear, and financial pressure tactics commonly used in phishing.

## Tools That Would Be Used in a Real Investigation
- **Email header analyzer** (e.g., MXToolbox, Google Admin Toolbox)
- **VirusTotal / URLScan.io** — to check if domains/links are flagged malicious
- **WHOIS lookup** — to check domain registration date (phishing domains are often newly registered)

## Summary
Both emails were confirmed as phishing attempts based on domain spoofing,
mismatched headers, urgency-based social engineering, and requests for
sensitive actions (credential entry / payment). IOCs were documented for
each case for future blocking/reference.
