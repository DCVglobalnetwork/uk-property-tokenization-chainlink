# 🏠🔗 UK Property Tokenization – Conceptual Oracle Layer

## Overview

This repository demonstrates a **conceptual framework for UK property tokenization** using Chainlink oracles.  
It provides a **generic, educational smart contract** connecting off-chain numeric data to on-chain logic.

> ⚠️ **Disclaimer:** Educational purposes only. No proprietary business, legal, or financial data is disclosed.

---

## Purpose

- Illustrate off-chain data integration into smart contracts  
- Provide a professional pattern for **oracle-driven tokenization frameworks**  
- Serve as a learning and testing resource for developers

---

## Architecture

1. 🔗 Oracle Layer – External numeric data → smart contract  
2. 🏠 Asset Layer – Tokenized property (ERC20/ERC721)  
3. ⚙️ Automation Layer – Financial flows, dividend/rent distribution  
4. 📜 Compliance Layer – Legal standards, ownership protection  

This repo focuses exclusively on the **oracle layer**.

---

## Contracts

- `ValuationOracle.sol` – Generic Chainlink oracle integration  
- Safe, reusable, event-logging enabled  
- Adaptable for fractionalized assets or DeFi integration  

---

## Contracts Folder

Create a folder called `contracts` and add your **ValuationOracle.sol**:

```text
contracts/
└─ ValuationOracle.sol
---

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";

/**
 * @title ValuationOracle
 * @notice Professional demonstration of connecting off-chain numeric data to on-chain smart contracts
 * @dev Generic, safe, and educational framework; demonstrates oracle integration for tokenized assets.
 *      Includes validation checks, scaling, and optional event logging for observability.
 *      Designed as a reusable template for fractionalized asset frameworks or DeFi integration.
 */
contract ValuationOracle {
    /// @notice Reference to a Chainlink price feed contract providing off-chain numeric data
    AggregatorV3Interface internal priceFeed;

    /// @notice Event emitted whenever the latest price is fetched from the oracle
    event PriceFetched(int price);

    /**
     * @notice Initializes the ValuationOracle with a specific Chainlink feed
     * @param feedAddress The address of the Chainlink Aggregator contract
     * @dev Ensures feed address is valid (non-zero) to prevent misconfiguration
     */
    constructor(address feedAddress) {
        require(feedAddress != address(0), "Feed address cannot be zero");
        priceFeed = AggregatorV3Interface(feedAddress);
    }

    /**
     * @notice Fetches the latest value from the Chainlink price feed
     * @return price The most recent numeric value reported by the oracle
     * @dev Emits a `PriceFetched` event for on-chain visibility and monitoring
     *      Returns int to account for potential negative indices in some feeds
     */
    function getLatestPrice() public returns (int price) {
        (, price, , ,) = priceFeed.latestRoundData();
        emit PriceFetched(price);
        return price;
    }

    /**
     * @notice Converts an external numeric value into a scaled on-chain representation
     * @param externalValue Value to convert (e.g., property price or metric from off-chain source)
     * @param conversionRate Scaling factor for unit conversion or currency adjustment
     * @return convertedValue Value normalized for on-chain use (e.g., compatible with ERC20/ERC721 decimals)
     * @dev Includes safety check to ensure the latest price is positive before conversion
     *      Uses 1e18 scaling to maintain precision and compatibility with standard token decimals
     */
    function convertValue(uint256 externalValue, uint256 conversionRate)
        public
        view
        returns (uint256 convertedValue)
    {
        int latestPrice = getLatestPrice();
        require(latestPrice > 0, "Latest price must be positive");

        // Perform scaled conversion for on-chain representation
        convertedValue = (externalValue * conversionRate * 1e18) / uint256(latestPrice);
        return convertedValue;
    }
}
