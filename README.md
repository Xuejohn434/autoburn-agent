# AutoBurn Agent

A trustless, autonomous Solana program that automatically buys and burns its own SPL token when the SOL price drops below a user-defined threshold, using a price oracle and a dedicated SOL reserve.

## Overview

AutoBurn Agent is a fully on-chain, non-custodial agent that:
- Monitors real-time SOL/USD price via the **Pyth Network oracle**.
- Triggers a token buy-and-burn via **Jupiter Aggregator** when price falls below a set threshold.
- Requires **zero manual intervention** after deployment—once configured and funded, it operates autonomously.

## How It Works (High Level)

1. **Price Monitoring**  
   The program periodically reads the latest SOL/USD price from the Pyth oracle.

2. **Trigger Check**  
   If the price is **below** the user-defined threshold (e.g., $150), the agent activates.

3. **Buy & Burn Execution**  
   - Uses a pre-funded **SOL reserve** (held in the program's vault) to swap SOL for its own SPL token via Jupiter.
   - Immediately burns all purchased tokens, reducing total supply.

4. **Repeat**  
   Continues monitoring; each price drop below the threshold triggers a new buy-and-burn cycle until the reserve is depleted.

## Key Components

- **Pyth Oracle**: Provides reliable, decentralized price feeds.
- **Jupiter Aggregator**: Ensures best-price swaps for token purchases.
- **On-Chain Vault**: Holds SOL reserve; only the program can access it.
- **Configurable Threshold**: Set at deployment (e.g., burn when SOL < $