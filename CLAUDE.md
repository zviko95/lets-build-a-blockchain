# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An educational blockchain implementation in Ruby, progressively building a mini-cryptocurrency across 6 stages. Each stage is standalone and runs independently.

## Running the Code

No build system. Run stages directly with Ruby.

**Install dependencies (once):**
```bash
gem install sinatra faraday colorize thread_safe activesupport
```

**Run a single node:**
```bash
ruby stage6/haseebcoin.rb <PORT>
```

**Run a two-node network (two terminals):**
```bash
ruby stage6/haseebcoin.rb 4567
ruby stage6/haseebcoin.rb 4568 4567  # second arg is peer port
```

**Run earlier stages:**
```bash
ruby stage1/haseebcoin.rb         # centralized ledger
ruby stage2/gossip.rb 4567        # gossip protocol demo
ruby stage3/pki.rb                # PKI key-pair demo
ruby stage4/proof_of_work.rb      # proof-of-work demo
ruby stage5/block.rb              # block/transaction demo
```

There are no tests or linters configured.

## Architecture: Progressive Stages

Each stage is self-contained and builds conceptually on the previous one:

| Stage | File(s) | Concept Added |
|-------|---------|---------------|
| 1 | `haseebcoin.rb` | Centralized ledger (Sinatra API, in-memory balances) |
| 2 | `gossip.rb`, `client.rb`, `helpers.rb` | Gossip protocol for distributed state sync |
| 3 | `pki.rb` | RSA key pairs, signing, signature verification |
| 4 | `proof_of_work.rb` | SHA256 nonce mining with configurable difficulty |
| 5 | `block.rb` | Block and Transaction classes, hash-linked chain |
| 6 | all of the above combined | Full peer-to-peer blockchain network |

## Stage 6 Architecture (Complete System)

**Core classes:**
- `Transaction` — holds sender/recipient/amount, signed with RSA private key
- `Block` — wraps a transaction with proof-of-work nonce; links to previous block via hash
- `BlockChain` — ordered chain of blocks; computes balances from transaction history; validates integrity
- `PKI` — generates RSA key pairs, signs data, verifies signatures (Base64-encoded)
- `Client` — Faraday-based HTTP client; used for gossip between nodes

**Runtime flow:**
1. First node creates a genesis block; subsequent nodes bootstrap by connecting to a peer
2. A background thread gossips every 3 seconds: fetches peer's chain, adopts it if longer and valid
3. User POSTs a transaction → it is signature-verified and balance-checked → mined into a block → appended to chain
4. `names.txt` maps RSA public keys to human-readable names for display

**Consensus rule:** always adopt the longest valid chain from peers.

**Key design decisions to preserve:**
- Balances are never stored; always computed by replaying the chain
- Block hashes include the previous block's hash (chain integrity)
- Proof-of-work difficulty = number of leading zero characters required in the hex hash
- Each node is its own Sinatra server; peer communication is plain JSON over HTTP
