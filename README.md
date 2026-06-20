# Phishing Email Analysis

This project demonstrates the analysis of two sample phishing emails to identify
signs of compromise, using header analysis and OSINT-style reasoning.

## Contents
- `sample_email_1_bank_alert.txt` — Sample phishing email impersonating a bank
- `sample_email_2_fake_job_offer.txt` — Sample phishing email impersonating a recruiter
- `sample_email_3_spear_phishing_it_helpdesk.txt` — Spear phishing email using a typosquatted university domain
- `sample_email_4_bec_invoice_fraud.txt` — Business Email Compromise (BEC) style invoice/wire fraud attempt
- `Phishing_Analysis_Report.md` — Full analysis, red flags, and IOCs documented for all four emails

## Skills Demonstrated
- Email header analysis (From, Reply-To, Return-Path, Received, X-Mailer, X-Originating-IP)
- Identification of spoofed, lookalike, and typosquatted domains
- IOC (Indicator of Compromise) documentation
- Social engineering pattern recognition (urgency, authority, secrecy)
- Business Email Compromise (BEC) and spear phishing detection
- Phishing triage methodology

## Tools Referenced
Wireshark, MXToolbox, VirusTotal, URLScan.io, WHOIS Lookup
