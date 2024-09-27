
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

## WhaleSwap: The Solution

WhaleSwap is a Time-Weighted AMM that solves these inefficiencies by distributing the trade over a longer time horizon, allowing for smoother execution. The key features of WhaleSwap include:

**1. Embedded CP AMM**: WhaleSwap still uses a constant product formula but extends it with time-weighting, ensuring that large traders have a option to choose long term orders in which swaps occur as a series of smaller, incremental trades. This prevents sudden price slippage by spreading the price impact over time.

**2. Arbitrage Opportunities**: As the embedded AMM gradually shifts prices towards a particular axis (due to the large trade), arbitrageurs can take advantage of price discrepancies between WhaleSwap and other exchanges. For instance, if the price of XFI is rising due to a large trade, arbitrageurs can buy XFI from external exchanges and sell on WhaleSwap, helping correct the price and reduce slippage for the original buyer.

**3.  Gas Efficiency**: By automating the execution of a large order as a sequence of smaller virtual transactions, WhaleSwap avoids the need for users to place multiple trades manually, significantly reducing gas fees.

## How WhaleSwap Achieves It?

**1. Order Placement:** A user places a large buy or sell order on WhaleSwap (e.g., 5 million USD worth of XFI tokens).

**2. Time-Weighted Execution:** WhaleSwap breaks down the large order into multiple smaller virtual trades executed over a specified duration. This gradual execution reduces the immediate impact on token prices, preventing high slippage.

**3. Price Adjustment:** The embedded CP AMM adjusts prices in real time as the small trades occur. However, the adjustment is gradual, minimizing the price shift seen in standard CP AMMs.

**4. Arbitrage Participation:** Arbitrageurs can spot the slow upward price movement on WhaleSwap and take advantage of the arbitrage by buying the token on centralized exchanges (or other DEXs) and selling on WhaleSwap, profiting from the discrepancy while also aiding in price correction.

**5. Fair Market Pricing:** As arbitrageurs continuously correct the price, the original large trader benefits from the market stabilizing around a fair price without incurring heavy slippage or distortions.

**6. Cost Efficiency:** Instead of manually placing a series of small trades, the WhaleSwap system automates the process, greatly reducing the gas fees that would otherwise be required for multiple transactions.