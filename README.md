# Blockchain Demo — How It Works

Interactive single-page demo explaining blockchain fundamentals to a layman.

## Live Site
- **GitHub:** https://github.com/SameerChawan/blockchain-demo
- **Render:** (deploy via Render dashboard — connect GitHub repo, static site)

## Tech Stack
- Single HTML file, zero dependencies
- Native Web Crypto API for SHA256 hashing
- Vanilla JavaScript, CSS, no frameworks

## Features

### Tab 1: SHA256 Hashing
- Type any text, see SHA256 hash update in real time
- Compare two inputs side by side — one character difference = completely different hash

### Tab 2: Blockchain Chain
- Reset shows 3 pre-mined, valid chained blocks (Genesis + 2 transactions)
- All fields editable: Previous Hash, Nonce, Data
- Change any field → chain breaks (red, TAMPERED)
- Mine blocks to find nonce producing hash starting with `0000`
- Demonstrates: tampering detection, proof of work, chain linkage

### Tab 3: Network Consensus
- 3 nodes (A, B, C) each with identical 5-block chains
- Tamper Node B → chain turns red
- Add New Node → picks longest valid chain, rejects tampered
- Sync Network → forces tampered node to replace its chain with verified copy
- Demonstrates: longest chain rule, self-healing network, consensus

## Deployment
- Static site — no build step needed
- Connect GitHub repo to Render.com as Static Site
- `render.yaml` included for auto-config
