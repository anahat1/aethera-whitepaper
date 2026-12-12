# Aethera Network Whitepaper

**Version 0.1 · Discussion draft · 12 December 2026**

[Download the Aethera Network whitepaper](./Aethera-Whitepaper-v0.1.pdf)  
[Open the public testnet wallet](https://wriggly-smartly-pendant.ngrok-free.dev/)

Aethera is developing a blockchain for native AETH transfers. The public mining testnet uses chain ID **88480006**. Test AETH is for testing. A mainnet date has yet to be announced.

## Public testnet RPCs

- [Primary RPC](https://wriggly-smartly-pendant.ngrok-free.dev/rpc)
- [Offsite backup RPC](https://aethera-testnet-rpc.vercel.app/rpc)

The backup forwards live calls while the primary is available. During a primary outage, it serves the most recent offsite checkpoint for balances and receipts. New transfers require the live testnet.

## Proposed protocol

- The mainnet mining schedule begins at zero initial supply, targets two seconds per mined block, and issues at most 1,000,000 AETH gross across four mining intervals.
- The protocol removes 15% of outstanding supply after the final reward of every mining interval, including the fourth. It applies the burn proportionally to wallet balances.
- Staking is proposed after mining closes. Lifetime staking issuance would be uncapped. The reward rate and validator admission rules are pending.
- [Mining policy reference vectors](./mining-policy-vectors.json) provide exact integer issuance, burn and remaining-supply values.

The two-second target is a mining parameter. Transfer finality and time to receipt are measured separately. The release candidate passed [sustained load, RPC failover, and clean replay on ten Linux VMs](https://buildkite.com/anahat1/aethera-validator-rehearsal/builds/8/list?sid=01a26bfc-54fc-4896-901e-4d7eb5cc4468&tab=output). Mainnet still requires wider wallet coverage, independently hosted validators and external review.
