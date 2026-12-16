# Threat Model Outline

Status: outline for proposal review. The full threat model is Milestone 1 work.

## Assets

Wallet owner authority, mandate budget, service execution rights, Receipt integrity, and the owner ability to revoke.

## Adversaries

A compromised or overreaching agent, a malicious service, a phishing site imitating a wallet signing prompt, and a network attacker replaying captured invocations.

## Threats and planned controls

Private key substitution. The agent never receives a private key or seed phrase. It only receives a signed, narrow mandate.

Unlimited allowance confusion. Typed data shows budget cap, currency, service scope, command, and expiry in wallet readable fields before signing.

Domain confusion. EIP-712 domain separation binds chain and verifying context where relevant. Vectors cover cross domain replay.

Replay. Every invocation carries a nonce. The service tracks spent nonce state and rejects a second use.

Attenuation bypass. A child delegation must never widen command, caveats, budget, audience, or validity window beyond its parent. Vectors cover each widening attempt.

Expiry and not before bypass. Validity window checks run at the service before execution, with machine readable rejection reasons.

Wrong audience or wrong command. Audience and command are signed fields and checked exactly.

Revocation delay. Mandates carry a revocation identifier. The reference service checks revocation status before execution and the demo proves a revoked mandate is rejected.

Budget race. Concurrent invocations must not overspend the cap. Budget state updates are atomic in the reference service and covered by a race test.

Receipt tampering. Changing outcome, amount, invocation identifier, or executor must break Receipt verification.

WebAuthn confusion. Challenge, origin, relying party, and user verification state are verified strictly, with negative vectors for each mismatch.

Malformed input. Non canonical DAG-CBOR and ambiguous typed data are rejected, never repaired silently.

## Out of scope

On chain UCAN verification, on chain storage of delegations or Receipts, custodial key management, and production agent hosting.
