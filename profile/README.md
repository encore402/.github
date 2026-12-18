# Encore402

Paid. Connection dropped. Recover the response — never pay twice.

Encore402 is idempotency recovery middleware for Stellar x402 paid APIs. When an AI agent pays for an API call and the settlement reply is lost, Encore402 recovers the exact original response on-chain via public Stellar RPC. Zero double charges, zero private facilitator APIs.

[![Live](https://img.shields.io/badge/Live-encore402.sieralabs.com-111111)](https://encore402.sieralabs.com)
[![Stellar Testnet](https://img.shields.io/badge/Stellar-Testnet_Protocol_30-7D00FF)](https://encore402.sieralabs.com)
[![20/20](https://img.shields.io/badge/Recovery-20%2F20_Testnet_Pass-2EA44F)](https://github.com/encore402/encore402)
[![License](https://img.shields.io/badge/License-MIT-blue)](https://github.com/encore402/encore402)

## Proof, not promises

- 20/20 dropped-reply trials recovered on Stellar Testnet, including a mid-flight restart
- Twin negative control: identical unpaid order stays locked, HTTP 409
- Guest XDR inspector, no wallet needed to evaluate
- Pay per recovery: $0.001 USDC only when a recovery succeeds, $0 on clean calls
- Open-source MIT Rust core, self-host free

## Start here

- Live demo: https://encore402.sieralabs.com
- Repository: https://github.com/encore402/encore402
- Built for Stellar Hacks: Full Orbit by [SIERA Labs](https://sieralabs.com)
