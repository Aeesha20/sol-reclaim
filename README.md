# ZEROED — Non-Custodial Solana Rent Reclaim

A lightweight, non-custodial web app built with **Rust (Axum)** and vanilla **HTML/JS** that scans zero-balance Solana token accounts (SPL Token & Token-2022) and reclaims locked rent directly back to the owner's wallet.

**Live App:** https://zeroed.onrender.com

## Security Architecture

- **Non-Custodial:** Never requests seed phrases or holds private keys.
- **5-Gate Backend Filter:**
  1. Zero-balance token accounts only
  2. Frozen accounts & Wrapped SOL excluded
  3. Foreign close-authority accounts excluded
  4. Token-2022 accounts with withheld fees excluded
  5. Burn and transfer instructions disabled
- **Independent Browser Byte Verifier:** Before any wallet prompt opens, the browser decodes the raw Solana transaction bytes client-side and verifies every instruction is strictly `CloseAccount` (opcode `9`) targeting only the official SPL Token or Token-2022 program, with 100% of rent routed to the connected wallet.

## Run Locally

```bash
cargo run
cat << 'EOF' > README.md
# ZEROED — Non-Custodial Solana Rent Reclaim

A lightweight, non-custodial web app built with **Rust (Axum)** and vanilla **HTML/JS** that scans zero-balance Solana token accounts (SPL Token & Token-2022) and reclaims locked rent directly back to the owner's wallet.

**Live App:** [https://zeroed.onrender.com](https://zeroed.onrender.com)

## Security Architecture

- **Non-Custodial:** Never requests seed phrases or holds private keys.
- **5-Gate Backend Filter:**
  1. Zero-balance token accounts only
  2. Frozen accounts & Wrapped SOL excluded
  3. Foreign close-authority accounts excluded
  4. Token-2022 accounts with withheld fees excluded
  5. Burn and transfer instructions disabled
- **Independent Browser Byte Verifier:** Before any wallet prompt opens, the browser decodes the raw Solana transaction bytes client-side and verifies every instruction is strictly `CloseAccount` (opcode `9`) targeting only the official SPL Token or Token-2022 program, with 100% of rent routed to the connected wallet.

## Run Locally

Run `cargo run` and open `[http://127.0.0.1:3000](http://127.0.0.1:3000)`.
