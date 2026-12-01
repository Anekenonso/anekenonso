# Hi, I'm Kenneth Okenwa

### Software Engineer · AI Agents · Fintech · On-Chain Settlement

I build AI agents that can be trusted with money — pairing LLM reasoning with deterministic smart contracts, confidential payment rails, and verifiable settlement.

- **24 merged pull requests** to external open-source repositories across Stellar/Soroban DeFi, developer tooling, and systems ([see all](https://github.com/pulls?q=is%3Apr+author%3AAnekenonso+is%3Amerged+-user%3AAnekenonso))
- **3-layer trust stack** shipped end to end: `AgentVault` for on-chain spend limits, `Sod Pay` for private settlement, and `veris` for deliverable verification
- **Open to remote software engineering roles** where AI is part of how the product is built, based in Nigeria

---

## Featured Projects

### [AgentVault](https://github.com/Anekenonso/AgentVault) · Rust (Soroban), TypeScript, Next.js, Vitest
Policy-enforced spending vault for autonomous AI agents on Stellar Soroban (**Spend** layer). [Live demo](https://agent-vault-bay.vercel.app)
- Decouples intelligence from authority: agent session keys hold zero funds and can only propose payments
- Smart contract auto-executes transfers strictly within hard on-chain caps to allowlisted merchants, routing anything else to a human-in-the-loop pending queue with an emergency kill-switch
- Verified with Rust contract tests, TypeScript bindings, red-team scripts, and 17 testnet transactions

### [Sod Pay](https://github.com/Anekenonso/Sod-Pay) · Rust (Tari Ootle WASM), TypeScript, Next.js, Vitest
Non-custodial private payment links on Tari Ootle where amounts stay confidential until mutual reveal (**Shield** layer). [Live demo](https://sod-pay.vercel.app)
- Locks payment amounts inside zero-knowledge confidential vaults, shielded from public block explorers
- Mints a sovereign non-fungible Claim Badge to the creator so only the rightful recipient can unlock funds, requiring mutual approval to reveal amounts for accounting or audit
- Includes a deployed Tari mainnet template and unit test suite

### [veris](https://github.com/Anekenonso/veris) · Solidity, TypeScript, Next.js, Circle USDC, Groq
Autonomous milestone escrow and cryptographic delivery reputation on Arc Testnet (**Verify** layer). [Live demo](https://veris-eosin.vercel.app/)
- Evaluates submitted deliverables against original acceptance criteria before releasing escrowed Circle USDC
- Mints signed delivery reputation events on-chain so future agents and protocols can hire on verifiable delivery history

### [CallScope](https://github.com/Anekenonso/CallScope) · TypeScript, React, Viem, Vitest
Calldata ledger and security examiner for DAO governance proposals on Ethereum and Base. [Live demo](https://callscope-five.vercel.app)
- Decodes raw executable Governor payloads into human-readable actions and flags privilege escalation (`grantRole`, `transferOwnership`, proxy upgrades)
- Keeps the deterministic analysis engine authoritative so parallel adversarial AI reviews (OpenServ SERV and Dolphin) cannot alter verified on-chain facts or downgrade security findings

### [Job-Getter](https://github.com/Anekenonso/Job-Getter) · Python, Docker, Next.js
AI-powered CV-to-remote-job discovery and ranking application. [Live demo](https://ai-jobgetter.vercel.app/)
- Parses uploaded PDF/DOCX CVs in memory without storing user profiles and ranks remote roles by skills, seniority, and work eligibility
- Automated GitHub Actions ingestion pipeline refreshes job caches daily

<details>
<summary><b>More projects</b></summary>

- [**IdentityForge**](https://github.com/Anekenonso/IdentityForge-Bot) (TypeScript, Sui, Walrus): verifiable cross-agent identity and memory reconstructed from a single Ed25519 delegate key, with 54/54 unit tests passing ([Live demo](https://identityforge.up.railway.app))
- [**FixLoop**](https://github.com/Anekenonso/FixLoop) (Python, Neatlogs): gated autonomous bug-fixer that blocks pull requests unless the exact failing test passes cleanly
- [**ScopeLock**](https://github.com/Anekenonso/ScopeLock) (Next.js, TypeScript, Zod, Vitest): deterministic scope-creep protection for freelance developers and software teams ([Live demo](https://scopelock-one.vercel.app))
- [**WhoWasRight**](https://github.com/Anekenonso/WhoWasRight) (Node.js, TypeScript, PostgreSQL, Sui/Walrus): sports prediction journal with cryptographically immutable credibility tracking ([Live demo](https://whowasright.onrender.com))

</details>

---

## Open-Source Contributions

Merged pull requests to external repositories in Stellar/Soroban DeFi, developer tooling, and systems:

| Project | Stack | What I contributed |
|---|---|---|
| [Smartdevs17 / stellarlend](https://github.com/Smartdevs17/stellarlend/pull/1837) | Rust (Soroban) | Implemented cross-pool collateral migration with deferred interest in lending contracts |
| [StellarDevHub / Web3-Student-Lab](https://github.com/StellarDevHub/Web3-Student-Lab/pull/1992) | Rust (Soroban) | Implemented dynamic liquidation bonding curve and bad-debt socialization |
| [StellarDevHub / soroban-playground](https://github.com/StellarDevHub/soroban-playground/pull/2143) | TypeScript, Rust | Fixed test compiler errors and integrated host diagnostic logging in the browser Soroban IDE |
| [NFTopia-Foundation / nftopia-stellar](https://github.com/NFTopia-Foundation/nftopia-stellar/pull/776) | TypeScript, NestJS | Wired single-entry dead-letter queue (DLQ) retry action in the Stellar/Soroban admin |
| [limitlessprojects / Go-Hybrid](https://github.com/limitlessprojects/Go-Hybrid/pull/374) | Go | Fixed ownership and sendability compiler check bypasses in wrapped move expressions |

[All merged pull requests](https://github.com/pulls?q=is%3Apr+author%3AAnekenonso+is%3Amerged+-user%3AAnekenonso)

---

## Tech Stack

**Primary languages:** TypeScript, Python, Node.js
**Smart contracts & systems:** Rust (Soroban, Tari Ootle), Solidity

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity"/>
</p>
<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/Stellar_Soroban-000000?style=flat-square&logo=stellar&logoColor=white" alt="Stellar Soroban"/>
  <img src="https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white" alt="Ethereum"/>
</p>

---

## Get in Touch

<p align="left">
  <a href="https://www.linkedin.com/in/okenwa-kenneth-nonso"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://x.com/symplyKen"><img src="https://img.shields.io/badge/@symplyKen-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://drive.google.com/file/d/1H-2GwiTP2b2p-4V8PSK-W1RriqiPH2LU/view?usp=sharing"><img src="https://img.shields.io/badge/Download_CV-555555?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV"/></a>
</p>
