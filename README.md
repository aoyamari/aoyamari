<p align="center">
  <img src="./header.png" alt="AOYAMA — manga header" width="100%" />
</p>

<h3 align="center">hi, Aoyama here 👋</h3>

<p align="center">
  enthusiast &amp; hackathon builder. i ship small, sharp tools around <b>AI agents</b>, <b>developer workflows</b>, and <b>on-chain data</b>, and i like builds that come with receipts: live demos, measured runs, and honest notes on what doesn't work.
</p>

<p align="center">
  <a href="https://x.com/callmeaoyama"><img src="https://img.shields.io/badge/X-@callmeaoyama-000000?style=flat-square&logo=x&logoColor=white" alt="X @callmeaoyama" /></a>
  <a href="https://github.com/aoyamari?tab=repositories"><img src="https://img.shields.io/badge/GitHub-all%20repos-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub repos" /></a>
</p>

---

## 🚀 Featured

**[hoodtap](https://github.com/aoyamari/hoodtap)** · *"Burn the chat."* A mobile-first used-car inspection app: a 3D hologram scanner, a walk-around checklist, and deal leverage, all grounded in real NHTSA complaints and recalls. OpenUI renders the UI, and every number on screen comes from NHTSA data.
🔗 [Live demo](https://hoodtap.netlify.app) · `OpenUI` · `Three.js` · `TypeScript` · `Netlify`

**[puddlebook](https://github.com/aoyamari/puddlebook)** · Live check of where CoinGecko's Solana token prices come from: the pool reserves CoinGecko reports vs the real on-chain vault balances, refreshed every 10 minutes. Read-only, and every locked balance carries a transaction signature.
🔗 [Live page](https://puddlebook.duckdns.org/) · [Demo video](https://youtu.be/GAwPHwboRAw) · `Python` · `Solana` · `CoinGecko API`

**[lockdress](https://github.com/aoyamari/lockdress)** · Overnight Postgres migration dress-rehearsal and lock/crash prover for Alembic. A real 6.61 h supervised run on a 1M-row Postgres 16 under live pgbench traffic found blocking that `squawk` let through.
`Python` · `TypeScript` · `Postgres 16` · `Alembic` · `Docker`

**[gembok](https://github.com/aoyamari/gembok)** · *Gembok* means padlock in Indonesian. A pure-Gno library of `/p/` objects (`Lock`, `Counter`, `peta.Map`) that only the realm that created them can change, with a live attack matrix. Deployed on Gno.land mainnet.
🔗 [On gno.land](https://gno.land/r/g1wqe0anscddfqgeqxdcgru6an0awzer8stq3c7e/gembok) · [Demo video](https://youtu.be/HGwMd-KyH5o) · `Gno`

**[specloop](https://github.com/aoyamari/specloop)** · Your spec is the test suite. Plain-sentence requirements in `spec.md` become Kane CLI browser tests; failures go back to your coding agent as fix prompts until every requirement is green. Runs as a Claude Code Stop hook, a file watcher, or in GitHub Actions.
🔗 [Live app](https://aoyamari.github.io/specloop/) · [Spec status](https://aoyamari.github.io/specloop/status/) · `JavaScript` · `Kane CLI` · `Claude Code`

**[forkquill](https://github.com/aoyamari/forkquill)** · Streams OpenUI Lang into native RPG Maker MV windows: branching visual-novel choices that appear while the model is still writing. Art via Monid, and a played story can be exported as ordinary MV events.
🔗 [Play it](https://forkquill.netlify.app) · [Demo video](https://youtu.be/Cou3PSDCH2U) · `JavaScript` · `OpenUI Lang` · `RPG Maker MV`

---

## 🤖 AI agents & dev tools

| Project | What it does | Stack |
|---|---|---|
| [**hermes-lean-mode**](https://github.com/aoyamari/hermes-lean-mode) | Hermes Agent plugin: runs a task on a cheap model with a dollar cap, auto-escalation when the cheap model fails, and an honest cost receipt. | Python |
| [**hermes-sql-dryrun**](https://github.com/aoyamari/hermes-sql-dryrun) | Hermes Agent plugin that asks the database (read-only) how many rows a `DELETE`/`UPDATE` would touch, and shows you before anything changes. SQLite + Postgres. | Python |
| [**flag-preflight**](https://github.com/aoyamari/flag-preflight) | Agent skill that changes Flagsmith feature flags safely: simulate → human approval → apply → verify → rollback. | Python |
| [**costslip**](https://github.com/aoyamari/costslip) | Passive receipt printer for Claude Code on Fireworks Nexus: server-reported cost per request, a setup `doctor`, a budget fuse, and per-commit git cost trailers. | Node.js |
| [**changelie**](https://github.com/aoyamari/changelie) | Finds undocumented behavioral changes between Python releases using a long-context model plus dual-venv replay of model-written probes. Case study: pytest 9.1.1 → 9.2.0. | Python |
| [**splitread**](https://github.com/aoyamari/splitread) | Catches split ticket readings before your team builds the wrong thing: two models read the same ticket and the divergence gets highlighted. [Live app](https://splitread.netlify.app) | TypeScript · Netlify AI Gateway + Blobs |
| [**rillbuf**](https://github.com/aoyamari/rillbuf) | An OpenUI Lang renderer for Emacs: streamed answers become live cards, tables, tabs, forms and charts in a buffer. [Demo video](https://youtu.be/fs0nykq8ynY) | Emacs Lisp · Node.js |

## ⛓️ On-chain & data

| Project | What it does | Stack |
|---|---|---|
| [**nibblet**](https://github.com/aoyamari/nibblet) | Paid x402 preflight on Base ($0.01 USDC) that says `GO`/`NO_GO` for buying a tokenized stock. Fees fund a no-withdraw vault whose agent buys only on a double `GO`. [Dashboard](https://nibblet.netlify.app/dashboard) | JavaScript · Base · x402 |
| [**void**](https://github.com/aoyamari/void) | *"Everyone counts what launches on NEAR. VOID counts what survives."* A re-runnable investment thesis that measures how long projects survive, cohort by cohort, and re-scores itself daily. [Live dashboard](https://aoyamari.github.io/void/) | Python · SQL |
| [**grind-token**](https://github.com/aoyamari/grind-token) | $GRIND, a memecoin where the meme is the mechanic: burn on transfer, agent staking, peer slashing, weekly ritual. | JavaScript |

## 🌙 Overnight & watch agents (Archil)

| Project | What it does | Stack |
|---|---|---|
| [**scrubtide**](https://github.com/aoyamari/scrubtide) | Zero-LLM overnight CSV-cleaning agent: plan → act → verify in Archil serverless microVMs, leaving a clean CSV, a quarantine CSV with reasons, and an audit log. [Demo video](https://youtu.be/-JHus70SskY) | Python · Node.js |
| [**quaylight**](https://github.com/aoyamari/quaylight) | Zero-LLM watch agent that keeps state, history and reports on an Archil disk and probes URLs via Archil serverless exec; reports what went live, went missing, or got stuck. | Node.js |

## 🧩 Apps

| Project | What it does | Stack |
|---|---|---|
| [**notchcard**](https://github.com/aoyamari/notchcard) | Agency revision-round tracking inside Jira: field-level brief versioning, a kickoff-locked rubric, and a classifier that tells cosmetic edits from material ones. [Demo video](https://youtu.be/FT4Y3r_36QY) | TypeScript · Atlassian Forge |

## 📘 Guides & earlier builds

- [**codeassist**](https://github.com/aoyamari/codeassist): step-by-step setup for running Gensyn's CodeAssist on a VPS (Docker, uv, tunnels).
- [**gensynimpek**](https://github.com/aoyamari/gensynimpek): Gensyn node guide (Indonesian).
- [**Aleo-Tiktacto**](https://github.com/aoyamari/Aleo-Tiktacto): tic-tac-toe written in Leo on Aleo.
- [**Polymer-Testnet**](https://github.com/aoyamari/Polymer-Testnet): Polymer IBC testnet run (Solidity app template).

---

## 🧰 Tech I build with

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Emacs%20Lisp-7F5AB6?style=flat-square&logo=gnuemacs&logoColor=white" alt="Emacs Lisp" />
  <img src="https://img.shields.io/badge/Gno-00ADD8?style=flat-square&logo=gno&logoColor=white" alt="Gno" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Hermes%20Agent-412991?style=flat-square&logo=hermes&logoColor=white" alt="Hermes Agent" />
  <img src="https://img.shields.io/badge/OpenUI%20Lang-FF6B6B?style=flat-square&logo=openui&logoColor=white" alt="OpenUI Lang" />
  <img src="https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white" alt="Netlify" />
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white" alt="Solana" />
  <img src="https://img.shields.io/badge/Base-0052FF?style=flat-square&logo=base&logoColor=white" alt="Base" />
  <img src="https://img.shields.io/badge/Gno.land-00ADD8?style=flat-square&logo=gno.land&logoColor=white" alt="Gno.land" />
</p>

<details>
<summary>🍴 forks</summary>

- [hermes-agent](https://github.com/aoyamari/hermes-agent): the agent that grows with you (fork of [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent))
- [tclk](https://github.com/aoyamari/tclk): HTLC/PTLC deal-making for agents that meet in a chat room (fork of [flop-labs/tclk](https://github.com/flop-labs/tclk))
- [Mahiruuu](https://github.com/aoyamari/Mahiruuu) (fork of [Azet17/Mahiruuu](https://github.com/Azet17/Mahiruuu))
- [wallet-gen](https://github.com/aoyamari/wallet-gen) · [octra](https://github.com/aoyamari/octra) · [avail-campaign-listing](https://github.com/aoyamari/avail-campaign-listing)

</details>
