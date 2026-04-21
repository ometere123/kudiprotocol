# kudiprotocol
Trustless cross-border payments protocol on Arc using USDC and transparent FX

Kudi Protocol is a decentralised remittance protocol that enables users to send money across borders using USDC with full transparency, instant settlement, and no intermediaries.

## Overview

Today’s remittance systems are:
- Expensive (hidden FX spreads, high fees)
- Slow (minutes to days)
- Opaque (users don’t see real rates)
- Custodial (you trust a company with your money)

Kudi Protocol replaces this with smart contracts.

- Funds are locked on-chain
- FX rates are visible before signing
- Settlement is deterministic
- No central party controls user funds

The protocol is the product.

## Current Status

V1 — Testnet (In Progress)

- Wallet-to-wallet USDC transfers on Arc
- Transparent FX quotes via Arc RFQ
- Simple web interface (connect → send → confirm)
- Full on-chain transaction visibility

## Architecture

Core contracts:
- `KudiTransfer.sol` — escrow and settlement logic

Stack:
- Solidity (EVM-compatible on Arc)
- Hardhat + OpenZeppelin
- Next.js + TypeScript (frontend)
- Ethers.js / Viem (wallet + contract interaction)

## How It Works

1. User connects wallet
2. Enters amount and recipient
3. Gets live FX quote
4. Confirms transaction
5. USDC is transferred via smart contract
6. Settlement completes in seconds

No custody. No intermediaries. No hidden logic.

## Roadmap

- V1: Testnet transfers (wallet-to-wallet)
- V2: Mainnet + NGN bank payouts + fiat on-ramp
- V3: Mobile app + multi-corridor support
- V4: Business accounts + API + liquidity pools
- V5: Open protocol + governance

## Why Arc

- Native USDC settlement
- Built-in FX (RFQ system)
- Sub-second finality
- Designed for real-world financial applications

## Vision

A world where sending money across borders is:
- Instant
- Transparent
- Trustless

## Contributing

This project is in active development.

Feedback, ideas, and contributions are welcome.

## Disclaimer

This project is currently on testnet.  
No real funds should be used until mainnet deployment.

---

Built by Papito
