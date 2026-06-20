# nulla-wallet — Nulla Network Privacy Wallet

Command-line wallet for the **Nulla Testnet**.  
Supports quantum (STARK) and homomorphic (Pedersen) private lanes.

---

## Quick start

```bash
# Linux x86_64 — make executable and run
chmod +x ./nulla-wallet
./nulla-wallet --help
```

---

## RPC flags

Every command needs at least one RPC endpoint. Pass them before the subcommand:

| Flag | Chain | Default endpoint |
|---|---|---|
| `--relay-rpc` | Nulla relay chain | `wss://146.70.106.62.nip.io/relay` |
| `--proofhub-rpc` | ProofHub para (quantum lane) | `wss://146.70.106.62.nip.io/proofhub` |
| `--scanproof-rpc` | ScanProof para (homomorphic lane) | `wss://146.70.106.62.nip.io/scanproof` |


---

## Commands

### Wallet management

```bash
# Create a new wallet (saves to ~/.nulla/wallet.json)
./nulla-wallet wallet create

# Show address and relay balance
./nulla-wallet --relay-rpc wss://146.70.106.62.nip.io/relay wallet info

# Restore from a mnemonic or SURI
./nulla-wallet wallet restore --suri "word1 word2 ... word12"
```

### Deposit (public → private)

```bash
# Quantum lane — STARK proof, ~30s, funds ProofHub pool
./nulla-wallet --proofhub-rpc wss://146.70.106.62.nip.io/proofhub \
  deposit quantum --amount 2000000000000

# Homomorphic lane — Pedersen commitment, <1s, funds ScanProof pool
./nulla-wallet --scanproof-rpc wss://146.70.106.62.nip.io/scanproof \
  deposit homomorphic --amount 2000000000000
```

> `1 NULLA = 1_000_000_000_000 planck`

### Show notes and coins

```bash
./nulla-wallet notes
```

### Withdraw (private → public, same parachain)

```bash
# Quantum note → public address on ProofHub
./nulla-wallet --proofhub-rpc wss://146.70.106.62.nip.io/proofhub \
  withdraw --note-id 0 --amount 2000000000000 --to <SS58_OR_0xHEX>

# Homomorphic coin → public address on ScanProof
./nulla-wallet --scanproof-rpc wss://146.70.106.62.nip.io/scanproof \
  withdraw-coin --coin-id 0 --amount 2000000000000 --to <SS58_OR_0xHEX>
```

### Transfer relay ↔ parachain (XCM)

```bash
# Relay → parachain (deposit NULLA to para)
./nulla-wallet --relay-rpc wss://146.70.106.62.nip.io/relay \
  transfer --para-id 2000 --amount 5000000000000 --to <SS58_OR_0xHEX>

# Parachain → relay (withdraw NULLA back to relay)
./nulla-wallet --proofhub-rpc wss://146.70.106.62.nip.io/proofhub \
  transfer-back --para-id 2000 --amount 5000000000000 --to <SS58_OR_0xHEX>
```

Para IDs: `2000` = ProofHub ·  `2002` = ScanProof · 



---

## Proof times

| Operation | Lane | Time |
|---|---|---|
| `deposit homomorphic` | ScanProof | < 1 s |
| `withdraw-coin` | ScanProof | < 1 s |
| `deposit quantum` | ProofHub | ~30 s |
| `withdraw` | ProofHub | ~2 min |

All proofs are built locally — no external service needed.

---

## Wallet file

`~/.nulla/wallet.json` — stores your mnemonic, SURI, notes and coins.  
**Back this file up.** Losing it means losing access to your private notes.

---

## Requirements

- Linux x86_64, glibc ≥ 2.18
- Internet access to the RPC endpoints above
- ~500 MB free RAM (quantum STARK proof)
