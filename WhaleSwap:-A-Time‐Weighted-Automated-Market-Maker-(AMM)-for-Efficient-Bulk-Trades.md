
## Introduction
Decentralized exchanges (DEXs) today rely heavily on constant product (CP) formulas for Automated Market Makers (AMMs). While effective for smaller trades, this model penalizes large transactions by inducing significant slippage and exposing users to miner extractable value (MEV) attacks (e.g., sandwiching). It also distorts the token’s market by creating sudden shortage of desired token as large trades are perceived as informed trades. WhaleSwap addresses these pain points by making use of a [Time weighted AMM (TWAMM)](https://www.paradigm.xyz/2021/07/twamm) that allows large trades to be filled over a prolonged duration, reducing slippage and offering competitive prices.

## Problem with Current CP AMMs

Constant Product AMMs inherently cause issues when large trades are executed. These problems are exacerbated in decentralized exchanges:

   **1.  High Slippage**: Large trades cause significant shifts in token prices due to the constant product formula. For example, buying 5 million USD worth of XFI tokens in a single trade will drastically move the price, leading to a poor execution rate for the trader.
   
   **2.  MEV Exploits**: Large transactions attract MEV bots, which front-run these trades to exploit price movements, further inflating costs for the trader.

   **3.  Market Distortion**: The presence of large trades in the mempool often signals to the market that an "informed" trader is making the move, causing others to adjust their positions accordingly, distorting the supply-demand balance of the token and introducing bias.

   **4.  Gas Inefficiency**: Executing a series of smaller trades manually or via scripts results in significant gas fees, especially in the Web3 ecosystem where each transaction carries a high cost.

## Centralized Solutions in Web2

In traditional financial markets (Web2), large institutional buyers can rely on brokers to split large orders into smaller, manageable chunks, thereby minimizing price impacts and ensuring efficient execution over time. This infrastructure does not exist in decentralized finance (DeFi), forcing users to rely on their own tools and incur inefficiencies.