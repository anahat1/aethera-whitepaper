# Aethera Network Whitepaper

**Version 0.1 · Discussion draft · 12 December 2026**

[Download the Aethera Network whitepaper](./Aethera-Whitepaper-v0.1.pdf)  
[Open the public testnet wallet](https://wriggly-smartly-pendant.ngrok-free.dev/)

Aethera is developing a blockchain for native AETH transfers. The public mining testnet uses chain ID **88480006**. Test AETH is for testing. A mainnet date has yet to be announced.

## Proposed protocol

- The mainnet mining schedule begins at zero initial supply, targets two seconds per mined block, and issues at most 1,000,000 AETH gross across four mining intervals.
- The protocol removes 15% of outstanding supply after the final reward of every mining interval, including the fourth. It applies the burn proportionally to wallet balances.
- Staking is proposed after mining closes. Lifetime staking issuance would be uncapped. The reward rate and validator admission rules are pending.
- [Mining policy reference vectors](./mining-policy-vectors.json) provide exact integer issuance, burn and remaining-supply values.

The two-second target is a mining parameter. Transfer finality and time to receipt are measured separately. The production release candidate still requires independent-host testing, wallet coverage, recovery verification and external review.
