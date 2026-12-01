---
title: Web3 Smart Contract Playbook
category: exploitation
tags:
- web3
- smart-contract
- immunefi
- reentrancy
- slither
order: 38
---

# Web3 Smart Contract Playbook

Purpose: Entry points and common high-impact classes for smart-contract bug bounties on Immunefi, Cantina, Sherlock, and Code4rena (2025–2026). Always use your own test accounts and stop at the minimal on-chain proof.

## Workflow

### Platform selection

- Immunefi: ongoing bounties, often multi-million dollar caps for critical DeFi issues.
- Cantina / Sherlock / Code4rena: time-boxed audit contests.
- Confirm scope (specific contracts, chains, and excluded issues) before any interaction.

### Static analysis and common classes

```bash
# Slither (install via pip or docker)
slither . --detect reentrancy-eth,unprotected-upgrade,arbitrary-send-eth

# Foundry for PoC
forge test --match-test testReentrancy -vv
```

High-signal classes from public methodologies:

| Class | Why it works | When to use |
|-------|--------------|-------------|
| Reentrancy | External call before state update | After spotting untrusted external calls |
| Access control | Missing onlyOwner or role checks | On privileged functions |
| Oracle manipulation | Spot price used without TWAP | On lending or liquidations |
| Flash-loan assisted | Borrow large capital for one tx | When logic depends on balance |

### Minimal PoC pattern

Deploy or interact with a forked mainnet, execute the attack transaction, assert the profit or state change, then revert. Never move real user funds.

## Pitfalls

- Most programs require a runnable PoC; narrative-only reports are rejected.
- Gas-only or theoretical issues without economic impact are frequently out of scope.
- KYC is often required before payout on large programs.

## Sources

- https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/README.md (web3 section)
- https://immunefi.com/bug-bounty/
- https://smartcontractshacking.com/tools/web3-auditing-competitions-and-bug-bounties

Related: [[Nuclei-Templates|nuclei]], [[Validation-Skill|validation]], [[Learning-Path|learning path]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[dorking-arsenal\|Dorking Arsenal]]
- [[learning-path\|Learning Path]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
