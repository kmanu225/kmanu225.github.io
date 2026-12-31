---
title: "Post-quantum migration: what changed in December 2026"
description: "Which public-key algorithms to replace first, the new NIST dates and where to start a migration."
date: 2026-12-31
lang: en
topic: system-security
guide_url: https://kmanu225.gitbook.io/cs/system-security/insights/post-quantum-migration
tags:
  - system-security
  - cryptography
icon: key
---

On 30 December 2026, five US agencies named the public-key algorithms to migrate first to post-quantum cryptography. The same day, NIST deprecated elliptic curves under 384 bits, including P-256 and Ed25519, and will disallow them for new use after 31 December 2027.

The trigger is not a quantum computer but mathematical discoveries that weaken confidence in some traditional algorithms. The agencies do not report any attack on a deployed system.

A migration starts with a few questions:

- Where is public-key cryptography used: TLS, SSH, VPN, PKI, code signing, HSMs?
- Are DSA or deprecated Diffie-Hellman groups still in use?
- Which data must stay secret for years, and is its key exchange already hybrid?
- Do the CAs, HSMs and clients support post-quantum algorithms?

The guide below covers the affected algorithms, the NIST and CNSA 2.0 timelines, the replacement standards and the ANSSI position in France.
