# PNP Markets: Comprehensive Guide

This repository contains a toolkit for interacting with the **PNP Protocol** on the **Base** blockchain. It allows you to create, trade, settle, and redeem prediction markets programmatically or via CLI scripts.

## 1. Overview

- **Purpose**: Build and interact with permissionless prediction markets.
- **Blockchain**: Base Mainnet.
- **Core SDK**: `pnp-evm`.
- **Key Features**:
  - **Create Markets**: Define questions, duration, and liquidity.
  - **Trade**: Buy/Sell "YES" or "NO" outcome tokens.
  - **Settle**: Resolve markets after they end (requires creator).
  - **Redeem**: Claim winnings.
  - **Capital Efficiency**: Uses a pAMM (Prediction AMM) model.

## 2. Getting Started

### Prerequisites
- Node.js & NPM
- A wallet with Base ETH (for gas) and collateral tokens (e.g., USDC).

### Installation
Clone the repo and install dependencies in the `scripts` folder:
```bash
cd scripts
npm install
```

### Environment Setup
Set up your environment variables:
```bash
export PRIVATE_KEY=<your_wallet_private_key>
export RPC_URL=<base_rpc_url>  # Optional, defaults to public endpoint
```
*Tip: Use a dedicated RPC (Alchemy/QuickNode) for production to avoid rate limits.*

## 3. Core Scripts

The `scripts/` directory contains 4 main scripts. Run them using `npx ts-node scripts/<script_name>.ts`.

### A. Create a Market (`create-market.ts`)
Creates a new prediction market.

**Usage:**
```bash
npx ts-node scripts/create-market.ts \
  --question "Will ETH hit $5k?" \
  --duration 24 \
  --liquidity 100 \
  --collateral USDC
```
**Key Flags:**
- `--question`: The text question.
- `--duration`: Duration in hours.
- `--liquidity`: Initial liquidity amount (in token units).
- `--collateral`: Token symbol (USDC, WETH) or address.

### B. Trade (`trade.ts`)
Buy or sell outcome tokens.

**Usage (Buy YES):**
```bash
npx ts-node scripts/trade.ts --buy --condition <ID> --outcome YES --amount 10
```
**Usage (Sell NO):**
```bash
npx ts-node scripts/trade.ts --sell --condition <ID> --outcome NO --amount 5 --decimals 18
```
**Key Flags:**
- `--condition`: The Market Condition ID (received upon creation).
- `--outcome`: YES or NO.
- `--amount`: Amount of collateral to spend (buy) or tokens to sell.

### C. Settle (`settle.ts`)
Resolves the market. Only the market creator can do this after the duration ends.

**Usage:**
```bash
npx ts-node scripts/settle.ts --condition <ID> --outcome YES
```
**Key Flags:**
- `--outcome`: The winning outcome (YES or NO).

### D. Redeem (`redeem.ts`)
Claim winnings after settlement.

**Usage:**
```bash
npx ts-node scripts/redeem.ts --condition <ID>
```

## 4. Programmatic Usage (SDK)

You can build custom agents using the `pnp-evm` package.

```typescript
import { PNPClient } from "pnp-evm";
import { ethers } from "ethers";

const client = new PNPClient({
  rpcUrl: "https://mainnet.base.org",
  privateKey: process.env.PRIVATE_KEY!,
});

// 1. Create
const { conditionId } = await client.market.createMarket({
  question: "Will X happen?",
  endTime: Math.floor(Date.now() / 1000) + 86400, // 24 hours
  initialLiquidity: ethers.parseUnits("100", 6).toString(),
});

// 2. Trade
await client.trading.buy(conditionId, ethers.parseUnits("10", 6), "YES");

// 3. Settle (after time)
const tokenId = await client.trading.getTokenId(conditionId, "YES");
await client.market.settleMarket(conditionId, tokenId);

// 4. Redeem
await client.redemption.redeem(conditionId);
```

## 5. Important Concepts

### Collateral
- You can use **any ERC20 token** as collateral.
- Common tokens on Base: USDC (6 decimals), WETH (18 decimals).
- Custom tokens can be used to add utility to your own project's token.

### Approvals
- The SDK handles ERC20 approvals automatically.
- It uses "infinite approval" on the first transaction to save gas for future trades.
- If you see `ERC20: transfer amount exceeds allowance`, wait a few seconds for the approval tx to mine.

### pAMM (Prediction AMM)
- The protocol uses a virtual liquidity model.
- Ensures markets are tradeable even with low initial liquidity.
- Prices automatically adjust based on buying/selling pressure (bonding curve).

## 6. Troubleshooting

- **Rate Limits**: If you get "over rate limit" errors, switch to a paid RPC provider.
- **Approvals**: If a trade fails immediately after creation, the approval transaction might still be pending. Wait 5-10 seconds.
- **Settlement**: Only the creator can settle. Ensure you are using the same wallet that created the market.
