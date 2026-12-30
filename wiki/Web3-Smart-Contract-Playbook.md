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


## Immunefi Volume and AI Triage Notes (additive 2026)

Immunefi reported submissions rising from ~7 800 in 2024 to ~33 900 in the first eleven months of 2026, with much of the increase AI-assisted. Validated critical findings also rose (0.80 per active program in 2026 vs 0.43–0.55 earlier). Programs use AI-assisted first review followed by human reproduction of every PoC.

Why it works: high volume is filtered before it reaches the project; a clean, reproducible PoC still gets through. When to use: when choosing which Immunefi program to invest time in and when preparing the submission.

Sources:
- https://www.comp.xyz/t/compound-x-immunefi-year-3-renewal/8316/4
- https://immunefi.com/bug-bounty/

Related: [[AI-Agentic-Workflows|agentic workflows]], [[Validation-Skill|validation]]

## Pitfalls

- Most programs require a runnable PoC; narrative-only reports are rejected.
- Gas-only or theoretical issues without economic impact are frequently out of scope.
- KYC is often required before payout on large programs.

## Sources

- https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/README.md (web3 section)
- https://immunefi.com/bug-bounty/
- https://smartcontractshacking.com/tools/web3-auditing-competitions-and-bug-bounties

Related: [[Nuclei-Templates|nuclei]], [[Validation-Skill|validation]], [[Learning-Path|learning path]]

## AI as Lead Generator for Smart-Contract Hunting (additive 2026)

Guardian Security (November 2026) notes that AI agents can map contracts, list fund-moving functions, draft attack sequences and scaffold Foundry handlers, but programs pay only for reproducible impact. Always run leads on a local fork; never against live contracts.

Why it works: leads are cheap and numerous; a minimized Foundry sequence with realistic actors and priced impact still passes triage. When to use: after static analysis (Slither) has flagged candidates and before writing the final PoC.

Sources:
- https://guardian.security/blog/ai-web3-bug-bounty-hunting/

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]]

## Immunefi High Ceilings and Tracking (additive 2026-12-31)

As of late December 2026 Immunefi continues to host programs with ceilings of $5M–$10M for critical findings (e.g., Sky, TENET, Spark, GMX, LayerZero, Stargate). bugbounty.fyi tracks live scope, rewards, and changes hourly across Immunefi and other platforms.

Why it works: high ceilings concentrate researcher attention; clean, minimal on-chain PoCs still clear AI-assisted triage. When to use: when selecting which protocol to invest deep review time in; always confirm current scope and excluded issues on the program page.

Sources:
- https://smartcontractshacking.com/tools/web3-auditing-competitions-and-bug-bounties/immunefi
- https://bugbounty.fyi/programs?sort=reward
- https://immunefi.com/bug-bounty/

Related: [[Bugbounty-Fyi-MCP|bugbounty.fyi MCP]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[dorking-arsenal\|Dorking Arsenal]]
- [[learning-path\|Learning Path]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
