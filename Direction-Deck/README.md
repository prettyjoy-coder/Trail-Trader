# FutureVault - Decentralized Prediction Markets

FutureVault is an advanced decentralized prediction market ecosystem built on the Stacks blockchain. It enables users to create, participate in, and resolve prediction markets on any future event while maintaining complete trustlessness and transparency.

## Overview

FutureVault provides a comprehensive platform where participants can stake STX tokens on event outcomes and earn proportional rewards based on prediction accuracy. The protocol features sophisticated market mechanics, automated resolution capabilities, and transparent fee structures designed for platform sustainability.

## Core Features

### Market Creation
- **Permissionless Market Creation**: Any user can create prediction markets with flexible outcome configurations
- **Flexible Outcomes**: Support for up to 20 different outcome choices per market
- **Detailed Market Information**: Markets include comprehensive descriptions and resolution deadlines

### Position Management
- **Real-time Position Tracking**: Users can establish and modify positions before market resolution
- **Dynamic Adjustments**: Add or reduce stakes on specific outcomes prior to resolution
- **Minimum Threshold Protection**: 0.1 STX minimum participation requirement

### Resolution System
- **Administrative Resolution**: Platform administrator can manually resolve markets after deadline
- **Automated Resolution**: Intelligent auto-resolution based on stake distribution analysis
- **Market Suspension**: Administrative capability to suspend markets when necessary

### Reward Distribution
- **Proportional Rewards**: Winners receive rewards proportional to their stake relative to total winning stakes
- **Transparent Fee Structure**: 2% ecosystem fee for platform sustainability
- **Complete Refunds**: Full refunds for suspended or disputed markets

## Technical Architecture

### Data Structures

**Primary Market Storage**
- Market question and detailed description
- Resolution target height and status
- Per-outcome stake totals
- Market originator and establishment data

**Position Tracking**
- Individual participant stakes per outcome
- Position modification timestamps
- Comprehensive holdings ledger

**Outcome Configuration**
- Outcome description labels
- Configured outcome count per market

### Key Constants

- **Minimum Position**: 0.1 STX (100,000 microSTX)
- **Ecosystem Fee**: 2% of gross rewards
- **Maximum Markets**: 1,000,000 market ID limit
- **Maximum Outcomes**: 20 outcomes per market

## Public Functions

### Market Operations

#### `establish-prediction-market`
Creates a new prediction market with specified parameters.

**Parameters:**
- `market-question-content` (string-ascii 256): The main market question
- `detailed-market-description` (string-ascii 1024): Comprehensive market description
- `resolution-target-height` (uint): Block height when market can be resolved
- `outcome-description-labels` (list): Array of outcome option descriptions

**Returns:** Market identifier for the newly created market

#### `establish-outcome-position`
Establishes or increases a position on a specific market outcome.

**Parameters:**
- `prediction-market-identifier` (uint): Target market ID
- `selected-outcome-index` (uint): Index of chosen outcome
- `position-stake-amount` (uint): STX amount to stake

#### `reduce-outcome-position`
Reduces an existing position on a specific market outcome.

**Parameters:**
- `prediction-market-identifier` (uint): Target market ID
- `selected-outcome-index` (uint): Index of outcome to reduce
- `position-reduction-amount` (uint): STX amount to withdraw

### Resolution Functions

#### `finalize-market-resolution`
**Admin Only**: Manually resolves a market by declaring the winning outcome.

**Parameters:**
- `prediction-market-identifier` (uint): Market to resolve
- `declared-winning-outcome-index` (uint): Index of winning outcome

#### `suspend-market-operations`
**Admin Only**: Suspends a market, enabling refunds for all participants.

**Parameters:**
- `prediction-market-identifier` (uint): Market to suspend

#### `execute-comprehensive-auto-resolution`
**Admin Only**: Processes automatic resolution for eligible markets based on stake distribution.

**Parameters:**
- `maximum-processing-capacity` (uint): Maximum number of markets to process

### Settlement Functions

#### `process-market-settlement`
Claims rewards for resolved markets or refunds for suspended markets.

**Parameters:**
- `prediction-market-identifier` (uint): Market to settle

## Read-Only Functions

### Market Information

#### `retrieve-market-configuration`
Returns complete market configuration data including stakes, status, and metadata.

#### `retrieve-market-outcome-specifications`
Returns outcome labels and configuration details for a specific market.

#### `retrieve-participant-holdings`
Returns a participant's stake distribution across all outcomes for a specific market.

### Platform Statistics

#### `retrieve-protocol-vault-balance`
Returns total STX balance held in the protocol vault.

#### `retrieve-platform-total-markets`
Returns total number of markets created on the platform.

#### `retrieve-aggregate-stx-under-management`
Returns total STX currently staked across all active markets.

### Calculations

#### `calculate-projected-reward-distribution`
Calculates potential reward for a participant if a specific outcome wins.

**Parameters:**
- `prediction-market-identifier` (uint): Target market
- `participant-wallet-address` (principal): Participant to calculate for
- `selected-outcome-index` (uint): Outcome index to simulate

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | ERR-ACCESS-DENIED | Insufficient permissions for operation |
| 101 | ERR-MARKET-FINALIZED | Market already resolved |
| 102 | ERR-MARKET-PENDING-RESOLUTION | Market resolution incomplete |
| 103 | ERR-POSITION-TOO-SMALL | Stake below minimum threshold |
| 104 | ERR-WALLET-BALANCE-INSUFFICIENT | Insufficient STX balance |
| 105 | ERR-MARKET-SUSPENDED | Market operations suspended |
| 106 | ERR-OUTCOME-CHOICE-INVALID | Invalid outcome selection |
| 107 | ERR-MARKET-DOES-NOT-EXIST | Market not found |
| 108 | ERR-DEADLINE-NOT-REACHED | Resolution deadline not met |
| 109 | ERR-QUESTION-FIELD-EMPTY | Empty market question |
| 110 | ERR-DESCRIPTION-FIELD-EMPTY | Empty market description |
| 111 | ERR-TOO-FEW-OUTCOMES | Minimum 2 outcomes required |
| 112 | ERR-REDUCTION-EXCEEDS-BALANCE | Reduction exceeds current stake |

## Usage Examples

### Creating a Market
```clarity
(establish-prediction-market 
  "Will Bitcoin reach $100,000 by end of 2024?"
  "Market resolves based on Bitcoin price at midnight UTC on December 31, 2024"
  u150000  ;; Target block height
  (list "Yes" "No"))
```

### Staking on an Outcome
```clarity
(establish-outcome-position u1 u0 u500000)  ;; Stake 0.5 STX on outcome 0
```

### Claiming Rewards
```clarity
(process-market-settlement u1)  ;; Claim from market 1
```

## Security Features

- **Trustless Operation**: No central authority controls market outcomes
- **Transparent Calculations**: All reward calculations are verifiable on-chain
- **Position Protection**: Users can modify positions until market resolution
- **Refund Guarantees**: Complete refunds for suspended markets
- **Access Controls**: Administrative functions restricted to platform administrator

## Fee Structure

FutureVault operates on a sustainable fee model:
- **Ecosystem Fee**: 2% of gross rewards
- **No Creation Fees**: Free market creation for all users
- **No Position Fees**: No fees for establishing or modifying positions

## Platform Statistics

The protocol maintains comprehensive statistics including:
- Total markets created
- Total STX under management
- Protocol vault balance
- Individual market performance metrics

## Development and Deployment

FutureVault is written in Clarity smart contract language for the Stacks blockchain. The contract includes comprehensive validation, error handling, and optimization for gas efficiency.

### Key Design Principles
- **Gas Optimization**: Efficient data structures and algorithms
- **Comprehensive Validation**: Thorough input validation and error handling
- **Modular Architecture**: Clean separation of concerns across functions
- **Scalability**: Support for high-volume market operations