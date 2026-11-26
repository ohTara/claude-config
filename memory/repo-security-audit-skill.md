---
name: repo-security-audit-skill
description: Cloudflare's security audit skill for AI agents - structured vulnerability discovery
metadata:
  type: reference
---

# Cloudflare Security Audit Skill

**Repo:** `~/projects/security-audit-skill` | **Source:** https://github.com/cloudflare/security-audit-skill

## What It Is
A coding-agent skill that orchestrates isolated agents through a 6-phase security audit:
1. **Reconnaissance** — map architecture, trust boundaries, input surfaces, prior evidence
2. **Coverage-led hunting** — assign isolated hunters from ledger units, record checks, coverage critics find gaps
3. **Candidate validation** — fresh verifier tries to disprove each unique candidate
4. **Structured output** — `confirmed`/`needs_validation`/`rejected` records to `findings.json` (validated against schema)
5. **Independent record verification** — fresh agents verify final source claims
6. **Target-neutral reporting** — derive `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`

## Key Principles
- **Only confirm established boundary failures** — keep source-grounded blocked leads as `needs_validation`
- **Adversarial validation** — the agent that checks a finding is never the agent that found it
- **Severity requires impact** — likelihood × impact, not checklist deviation
- **Defense-in-depth gaps are not vulnerabilities** — if Layer A prevents attack, Layer B absence is hardening note
- **Multiple runs improve coverage** — single run finds ~50% of vulnerabilities found by repeated runs

## Attack Classes Covered (via reference files)
- `AI-AND-LLM.md` — prompt injection, agent/tool, output handling
- `WEB-PROTOCOL-AND-AUTH.md` — HTTP request-framing, cache, auth protocols
- `CLIENT-SIDE.md` — DOM injection, messaging trust, UI redress, prototype pollution
- `CLOUD-AND-DEPLOYMENT.md` — IAM, IaC, container, serverless, ingress, runtime config
- `SUPPLY-CHAIN-AND-RELEASE.md` — dependency, CI, release, signing, update, plugin
- `PROTOCOLS-RPC-AND-MESSAGING.md` — RPC, serialization, queue, broker, webhook, streaming
- `MEMORY-SAFETY-AND-BINARY.md` — native targets
- `DATA-ISOLATION-AND-LIFECYCLE.md` — tenant isolation, cache, backup, deletion, restore

## Usage
```bash
# Install via Skills CLI
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit

# Then ask your agent:
"security audit this codebase"
"find security vulnerabilities in ./src"
"do a security review, output to ~/audits/my-project"
```

## Relevance for You
- **Cloud Specialist ITS** — directly applicable to "Costruisci, Attacca e Difendi una Web App su Azure" lab (Omnia System)
- **Terraform/Ansible/Checkov** — supply chain and cloud/deployment attack classes map to your stack
- **Wazuh SIEM / ModSecurity WAF** — detection/validation patterns align with Blue Team phase

## Files to Reference
- `SKILL.md` — setup, core principles, workflow overview, anti-patterns
- `VALIDATION-AND-REPORTING.md` — phases 3-6 details
- `report-schema.json` — JSON schema for findings
- `validate-findings.cjs` / `validate-coverage-ledger.cjs` — zero-dependency validators

**Perché:** Framework per security audit strutturati con agenti isolati, validazione avversaria, report target-neutral. Direttamente applicabile ai laboratori ITS (Omnia System: Red Team → Blue Team).
**Come applicare:** Usa `security audit this codebase` su repo Terraform/Ansible/Python; riferiti ad `ATTACK-CLASSES.md` per categorie vulnerabilità; integra con Checkov/GitHub Actions per CI.