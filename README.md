<h1 align="center">Kenneth Okenwa</h1>

<p align="center">
  <b>Software engineer building AI agents that can be trusted with money</b><br/>
  <sub>Agentic systems · fintech · on-chain settlement · Nigeria · open to remote roles</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Stellar_Soroban-000000?style=flat&logo=stellar&logoColor=white" alt="Soroban"/>
  <img src="https://img.shields.io/badge/Ethereum-3C3C3D?style=flat&logo=ethereum&logoColor=white" alt="Ethereum"/>
</p>

---

## Where the trust boundary sits

Prompt instructions are not security controls. When an AI agent touches payments, escrow, or governance, the model should propose actions while deterministic code holds the keys and enforces the rules.

```text
Agent proposes action  ──▶  Deterministic contract / validator  ──▶  On-chain settlement
   (ambiguity)                 (hard caps, proofs, checks)            (finality & audit)
```

I build the layers that sit between an agent and a wallet:

| Layer | Question it answers | System | Live |
|---|---|---|---|
| **Spend** | What is this agent allowed to do with funds | **[AgentVault](https://github.com/Anekenonso/AgentVault)** — holds zero funds in agent session keys; enforces hard spend caps and merchant allowlists inside a Stellar Soroban contract | [Demo](https://agent-vault-bay.vercel.app) |
| **Shield** | How do you settle without broadcasting amounts | **[Sod Pay](https://github.com/Anekenonso/Sod-Pay)** — private payment links on Tari Ootle where amounts stay in confidential vaults until mutual reveal and a claim badge releases funds | [Demo](https://sod-pay.vercel.app) |
| **Verify** | Did the work meet acceptance criteria before payout | **[veris](https://github.com/Anekenonso/veris)** — evaluates deliverables against milestone criteria, releases escrowed Circle USDC on Arc, and mints signed delivery reputation | [Demo](https://veris-eosin.vercel.app/) |

---

## Right now

- **[CallScope](https://github.com/Anekenonso/CallScope)** — decodes raw Ethereum and Base DAO governance calldata into human-readable actions, flags privilege escalation, and pairs deterministic checks with adversarial AI reviews ([Demo](https://callscope-five.vercel.app))
- **[Job-Getter](https://github.com/Anekenonso/Job-Getter)** — parses a CV in memory without storing user profiles and ranks remote roles by skills, seniority, and work eligibility ([Demo](https://ai-jobgetter.vercel.app/))
- **Open to remote software engineering roles** where AI is part of how the product is built

---

## Open source

Merged pull requests to external repositories in the Stellar/Soroban and systems ecosystem:

- [`Smartdevs17/stellarlend`](https://github.com/Smartdevs17/stellarlend) — Cross-pool collateral migration with deferred interest in Soroban lending contracts ([#1837](https://github.com/Smartdevs17/stellarlend/pull/1837))
- [`StellarDevHub/Web3-Student-Lab`](https://github.com/StellarDevHub/Web3-Student-Lab) — Dynamic liquidation bonding curve and bad-debt socialization in smart contracts ([#1992](https://github.com/StellarDevHub/Web3-Student-Lab/pull/1992))
- [`StellarDevHub/soroban-playground`](https://github.com/StellarDevHub/soroban-playground) — Fixed test compiler errors and integrated host diagnostic logging in the browser Soroban IDE ([#2143](https://github.com/StellarDevHub/soroban-playground/pull/2143))
- [`NFTopia-Foundation/nftopia-stellar`](https://github.com/NFTopia-Foundation/nftopia-stellar) — Wired single-entry dead-letter queue retry action in the Stellar/Soroban admin ([#776](https://github.com/NFTopia-Foundation/nftopia-stellar/pull/776))
- [`limitlessprojects/Go-Hybrid`](https://github.com/limitlessprojects/Go-Hybrid) — Closed ownership and sendability compiler check bypasses in wrapped move expressions ([#374](https://github.com/limitlessprojects/Go-Hybrid/pull/374))

[Browse all merged PRs](https://github.com/pulls?q=is%3Apr+author%3AAnekenonso+is%3Amerged)

---

## Engineering principles

- **Constraints live in code, not prompts** — if a rule matters, enforce it where the model cannot talk its way around it.
- **Evidence over assertions** — every determination, payout, or score should trace back to the inputs and contracts that produced it.
- **Ship, then try to break it** — put a live demo in production, then run adversarial checks before anyone else does.

---

<p align="center">
  <a href="https://www.linkedin.com/in/okenwa-kenneth-nonso"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://x.com/symplyKen"><img src="https://img.shields.io/badge/@symplyKen-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://drive.google.com/file/d/1H-2GwiTP2b2p-4V8PSK-W1RriqiPH2LU/view?usp=sharing"><img src="https://img.shields.io/badge/Download_CV-555555?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV"/></a>
</p>
