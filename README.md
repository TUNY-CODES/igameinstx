## Gaming Platform Smart Contract

## Summary
This smart contract and documentation for **Gamin**, a decentralized gaming ecosystem that enables true ownership of in-game assets through blockchain technology.  
The contract is written in **Clarity** and manages asset minting, trading, ownership, and player statistics.

## Overview
Gamin is a play-to-earn gaming platform built on the Stacks blockchain.  
It allows players to own, trade, and track in-game assets securely using blockchain smart contracts.

## Key Features
- **Asset Ownership:** Players have verifiable, on-chain ownership of their gaming assets  
- **Asset Trading:** Marketplace functionality for buying and selling game items  
- **Player Statistics:** Tracks experience points and levels on-chain  
- **Transferable Assets:** Supports both transferable and non-transferable (soulbound) assets  

## Smart Contract Functions

### Administrative Functions
- `mint-asset`: Create new gaming assets (restricted to contract owner)

### Player Functions
- `transfer-asset`: Transfer an owned asset to another player  
- `list-asset`: List an owned asset for sale in the marketplace  
- `purchase-asset`: Purchase a listed asset  
- `update-player-stats`: Update player experience and level data  

### Read-Only Functions
- `get-asset-details`: Retrieve metadata for a specific asset  
- `get-asset-price`: Get the marketplace price of an asset  
- `get-player-stats`: View player statistics  
- `get-total-assets`: Get total number of minted assets  

## Data Structures

### Assets
```clarity
{
  asset-id: uint,
  owner: principal,
  metadata-uri: string-utf8,
  transferable: bool
}
