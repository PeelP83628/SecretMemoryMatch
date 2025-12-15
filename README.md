# 🎰 FHE Secret Memory Match — Zama FHEVM DApp

Blind Target Range lets an admin set an encrypted target interval on the X axis, while players submit encrypted shot coordinates.  
The contract compares encrypted X against the hidden interval and returns only an encrypted hit level: `center / near / far`, without revealing either the bounds or the attempts.

---
## Contract
- **Contract name:** `SecretMemoryMatch`
- **Network:** Sepolia
- **Contract address:** `0xA47a51375f8F55d3174114EF4d9e7F9Ee7E6a6d4` 
- **Relayer SDK:** `@zama-fhe/relayer-sdk` (v0.3.x required)

---

## Features

- Encrypted secret interval `[L, R]` stored on-chain as `euint16` bounds.
- Players submit encrypted shot coordinates `X` as `euint16`.
- Homomorphic hit classification:
  - 0 = `center`
  - 1 = `near`
  - 2 = `far`
- Only the encrypted hit level is stored per player; no plaintext coordinates or bounds.

Modern glassmorphic UI built with pure HTML + CSS.  
Powered by Zama Relayer SDK v0.3.0-5 and Ethers.js v6.15.

---

Modern glassmorphic UI built with pure HTML + CSS.  
Powered by Zama Relayer SDK v0.3.0-5 and Ethers.js v6.15.


Zero knowledge of inputs — full privacy preserved

Modern dual-column glassmorphic UI built with pure HTML + CSS

Powered by Zama Relayer SDK v0.3.0 and Ethers.js v6

🛠 Quick Start
Prerequisites

Node.js ≥ 20

npm / yarn / pnpm

MetaMask or any injected Ethereum-compatible wallet

## Installation (development)
1. Clone repo  
```bash
git clone <repo-url>
cd health-metric-zone
Install dependencies (example)

npm install
# or
yarn install

Install Zama Relayer SDK on frontend

npm install @zama-fhe/relayer-sdk @fhevm/solidity ethers

Build & deploy (Hardhat)

npx hardhat clean
npx hardhat compile
npx hardhat deploy --network sepolia
Make sure your hardhat.config.js includes the Zama config and the Solidity version ^0.8.27.


Make sure `hardhat.config.js` has the fhEVM config and Solidity `^0.8.27`.

---

## Frontend (Quickstart)

1. Open `frontend/index.html`.  
2. Set `CONFIG.CONTRACT_ADDRESS` to the deployed contract address.  
3. Serve with a local static server (for COOP/COEP headers required by Relayer web workers):

npx serve frontend

4. In the browser:
   - Connect MetaMask.  
   - Admin:
     - Use Relayer: `createEncryptedInput(contractAddress, userAddress)` → `add16(L)`, `add16(R)`.  
     - Call `submitInterval(bytes32,bytes32,bytes)` on the contract.  
   - Player:
     - Encrypt X with `add16(X)` and call `submitShot(bytes32,bytes)`.  
   - Compute hit zone with `computeHit(intervalId, shotId, encNearRadius, encCenterRadius, attestation)`.  
   - Fetch handle via `hitHandle(intervalId, shotId)`.  
   - Call `makeHitPublic(intervalId, shotId)` then:

const out = await relayer.publicDecrypt([handle]);
const v = out.clearValues[handle] ?? out.clearValues[handle.toLowerCase()];
const zone = Number(v); // 0,1,2

---

## Developer Tips

- Near/center radiuses are encrypted on the frontend as two `add16` in a single encrypted input.
- Always use contract getters like `hitHandle(...)` which return `FHE.toBytes32(...)` for valid handles.
- Decrypt only after `FHE.makePubliclyDecryptable(...)` has been called on-chain.

---

## Project Structure

---

# Security & Privacy
The contract never stores plain health data.
FHE.allow and FHE.allowThis are used so only authorized parties (owner + contract) can decrypt.
Users must protect their wallets and local attestation proofs — if lost, privacy is still preserved (attestations are on inputs).

# Common Commands:

Compile: npx hardhat compile
Deploy: npx hardhat deploy --network sepolia
Serve frontend: npx serve frontend or any static server

Troubleshooting
If publicDecrypt returns undefined: ensure you passed a clean bytes32 handle and that the contract used FHE.makePubliclyDecryptable(...).
If Relayer worker fails in browser: ensure server sends Cross-Origin-Opener-Policy: same-origin and Cross-Origin-Embedder-Policy: require-corp headers.

📁 Project Structure
tinderdao-private-match/
├── contracts/
│   └── SecretMemoryMatch.sol                # Main FHE-enabled matchmaking contract
├── deploy/                                  # Deployment scripts
├── frontend/                                # Web UI (FHE Relayer integration)
│   └── index.html
├── hardhat.config.js                        # Hardhat + FHEVM config
└── package.json                             # Dependencies and npm scripts

📜 Available Scripts
Command	Description
npm run compile	Compile all smart contracts
npm run test	Run unit tests
npm run clean	Clean build artifacts
npm run start	Launch frontend locally
npx hardhat deploy --network sepolia	Deploy to FHEVM Sepolia testnet
npx hardhat verify	Verify contract on Etherscan
🔗 Frontend Integration

The frontend (pure HTML + vanilla JS) uses:

@zama-fhe/relayer-sdk v0.3.0

ethers.js v6.13

Web3 wallet (MetaMask) connection

Workflow:

Connect wallet

Encrypt & Submit a preference query (desired criteria)

Compute match handle via computeMatchHandle()

Make public the result using makeMatchPublic()

Publicly decrypt → get final result (MATCH ✅ / NO MATCH ❌)

🧩 FHEVM Highlights

Encrypted types: euint8, euint16

Homomorphic operations: FHE.eq, FHE.and, FHE.or, FHE.gt, FHE.lt

Secure access control using FHE.allow & FHE.allowThis

Public decryption enabled with FHE.makePubliclyDecryptable

Frontend encryption/decryption handled via Relayer SDK proofs

📚 Documentation

Zama FHEVM Overview

Relayer SDK Guide

Solidity Library: FHE.sol

Ethers.js v6 Documentation

🆘 Support

🐛 GitHub Issues: Report bugs or feature requests

💬 Zama Discord: discord.gg/zama-ai
 — community help

📄 License

BSD-3-Clause-Clear License
See the LICENSE
 file for full details.