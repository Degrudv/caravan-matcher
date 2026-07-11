> EXPERIMENTAL — TEST NETWORK ONLY — NOT A FINANCIAL PRODUCT OR SERVICE — NO REAL FUNDS — AS IS, NO WARRANTY, NO LIABILITY — USE AT YOUR OWN RISK

# caravan-matcher

caravan-matcher is the off-chain matching engine for the Caravan protocol. It clusters sealed intents, walks supplier tier-curves, and computes uniform-price clearing for pooled orders. Matching results are committed on-chain via Merkle commitments, with per-participant inclusion receipts enabling independent verification. On testnet, attestation of matcher execution integrity is exposed through a mock TEE interface pending real trusted-execution integration. This repository is scaffolding only; matching, clustering, and commitment logic will be implemented in subsequent milestones.

**Status:** pre-alpha scaffold

## License

This repository is licensed under the **Business Source License 1.1 (BSL-1.1)**. The Licensed Work converts to the Change License, **GPL-2.0-or-later**, on the Change Date specified in [LICENSE](./LICENSE). The Additional Use Grant is currently `None` (draft, pending counsel review — gate G5-LICENSE). See [LICENSE](./LICENSE) for the full parameters and license text.

---

Part of the Caravan protocol — see `caravan-protocol-spec` for the canonical spec.
