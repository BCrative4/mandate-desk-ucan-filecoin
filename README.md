# Mandate Desk

Wallet-readable UCAN delegation and receipts for Filecoin agents.

Mandate Desk gives users a clear way to grant an agent a narrow, revocable mandate — and gives services verifiable receipts showing the agent acted within it.

**Status:** Grant proposal draft for Filecoin ProPGF R&D RFP 3. Funding has not been approved, and this project is not production-ready.

## Problem

Agents acting on behalf of users need narrow, revocable mandates that clearly bound what they may do, for how long, and under which conditions. Giving an agent a private key or a broad token allowance grants far more authority than a task requires and makes that authority hard to inspect, limit, or withdraw. Without a wallet-readable delegation format and a standard receipt, users cannot easily understand what they approved, agents cannot prove they stayed within their mandate, and counterparties such as Filecoin services cannot verify the resulting evidence consistently.

## Solution

Mandate Desk explores UCAN-based delegation that a wallet can present in human-readable form before signing, together with receipts that record what was invoked under a delegation. The work focuses on interoperable signing formats, a receipt specification draft, adversarial test vectors, and a Filecoin Pay reference flow that demonstrates how a bounded mandate can be used in a real payment-adjacent workflow without handing an agent unrestricted control of funds.

## Planned deliverables

- EIP-712 varsig codec
- WebAuthn varsig support
- UCAN Receipt specification draft
- Adversarial interop test vectors
- Filecoin Pay reference flow

## Proposed milestones

| Milestone | Scope | Proposed budget | Target date |
| --- | --- | ---: | --- |
| 1 | EIP-712 varsig codec, WebAuthn varsig support, and initial specification notes | 8,000 USDC | 28 February 2027 |
| 2 | UCAN Receipt specification draft and adversarial interop test vectors | 12,000 USDC | 11 April 2027 |
| 3 | Filecoin Pay reference flow, documentation, and final interop report | 10,000 USDC | 23 May 2027 |

These milestones, budgets, and dates are proposed for the grant application and are subject to review and approval.

## Verification approach

- Publish specification drafts and reference code in this repository for public review.
- Provide adversarial interop test vectors covering malformed, expired, revoked, and out-of-scope delegations and receipts.
- Demonstrate the Filecoin Pay reference flow end to end against the published vectors.
- Document known limitations, security assumptions, and unresolved design questions rather than claiming production readiness.

## Non-goals

- No production agent framework
- No consumer wallet
- No on-chain UCAN verifier
- No on-chain storage of delegations, invocations, or receipts

## Lead

Muhammad Rafiqurrahman Hidayat

## Contact

- Email: rafiq21062000@gmail.com
- Telegram: @DexStation

## Licence

MIT
