# 🤖 DCA Bot - Automated Dollar-Cost Averaging on Stacks

## 📋 Overview

The **DCA Bot** is a smart contract that enables automated, periodic STX purchases using a dollar-cost averaging strategy. Users deposit STX into the contract, configure their purchase schedule, and the bot executes buys automatically based on their defined frequency.

## ✨ Key Features

- 💰 **Deposit & Withdraw**: Manage your STX balance within the contract
- ⏰ **Flexible Scheduling**: Set custom purchase amounts and frequencies (in blocks)
- 🔄 **Automated Execution**: Execute purchases when schedules are due
- ⏸️ **Pause/Resume**: Full control over your DCA schedule
- 📊 **Performance Tracking**: Monitor total purchased amount and purchase count
- 🔒 **Secure**: Each user controls only their own schedule and balance

## 🚀 Getting Started

### Prerequisites

- Clarinet installed
- Basic understanding of Clarity smart contracts
- STX for deposits

### Installation

1. Clone this repository
2. Deploy the `dca-bot.clar` contract using Clarinet
3. Interact via Clarinet console or your preferred Stacks wallet

## 📖 Usage Guide

### 1️⃣ Deposit STX

```clarity
(contract-call? .dca-bot deposit u1000000)
```

Deposit STX into your DCA Bot balance (amount in micro-STX).

### 2️⃣ Create a Schedule

```clarity
(contract-call? .dca-bot create-schedule u100000 u144)
```

- `amount-per-purchase`: Amount to buy each time (micro-STX)
- `frequency-blocks`: How often to buy (blocks between purchases)
  - Example: `u144` ≈ 1 day (assuming ~10 min blocks)

### 3️⃣ Execute a Purchase

```clarity
(contract-call? .dca-bot execute-purchase tx-sender)
```

Anyone can trigger execution for any user when their schedule is due. The bot checks:
- ✅ Schedule is active
- ✅ Enough blocks have passed
- ✅ User has sufficient balance

### 4️⃣ Manage Your Schedule

**Update Schedule:**
```clarity
(contract-call? .dca-bot update-schedule u200000 u288)
```

**Pause Schedule:**
```clarity
(contract-call? .dca-bot pause-schedule)
```

**Resume Schedule:**
```clarity
(contract-call? .dca-bot resume-schedule)
```

**Delete Schedule:**
```clarity
(contract-call? .dca-bot delete-schedule)
```

### 5️⃣ Withdraw Funds

```clarity
(contract-call? .dca-bot withdraw u500000)
```

Withdraw STX from your balance (remaining after purchases).

## 🔍 Read-Only Functions

### Check Your Balance
```clarity
(contract-call? .dca-bot get-balance 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### View Your Schedule
```clarity
(contract-call? .dca-bot get-schedule 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### Check If Purchase Is Due
```clarity
(contract-call? .dca-bot is-purchase-due 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### Get Next Purchase Block
```clarity
(contract-call? .dca-bot get-next-purchase-block 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### View User Stats
```clarity
(contract-call? .dca-bot get-user-stats 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

### Get Protocol Stats
```clarity
(contract-call? .dca-bot get-total-volume)
(contract-call? .dca-bot get-total-users)
```

## 🏗️ Contract Architecture

### Data Structures

**User Balances Map:**
- Tracks deposited STX for each user

**DCA Schedules Map:**
- `amount-per-purchase`: STX amount per buy
- `frequency-blocks`: Blocks between purchases
- `last-purchase-block`: Last execution block
- `total-purchased`: Cumulative STX purchased
- `purchase-count`: Number of purchases executed
- `active`: Schedule status (active/paused)

### Error Codes

- `u100`: Owner only
- `u101`: Insufficient balance
- `u102`: Invalid amount
- `u103`: Schedule not found
- `u104`: Schedule not due
- `u105`: Invalid frequency
- `u106`: Transfer failed
- `u107`: Schedule already exists
- `u108`: Unauthorized

## 💡 Use Cases

1. **Long-term HODLers**: Automatically accumulate STX over time
2. **Risk Mitigation**: Reduce timing risk by spreading purchases
3. **Disciplined Investing**: Remove emotion from buying decisions
4. **Set-and-Forget**: Automated execution without manual intervention

## 🎯 Example Workflow

```clarity
;; 1. Deposit 10 STX
(contract-call? .dca-bot deposit u10000000)

;; 2. Create weekly schedule for 1 STX purchases
(contract-call? .dca-bot create-schedule u1000000 u1008)

;; 3. Wait for ~1 week (1008 blocks)

;; 4. Execute purchase (can be called by anyone)
(contract-call? .dca-bot execute-purchase tx-sender)

;; 5. Check stats
(contract-call? .dca-bot get-user-stats tx-sender)
```

## 🔐 Security Considerations

- Users can only withdraw their own balance
- Users can only modify their own schedule
- Execution can be triggered by anyone (trustless automation)
- No admin functions that can access user funds
- All transfers are atomic and safe

## 📚 What You'll Learn

- ✅ Scheduled execution patterns in Clarity
- ✅ Automated trading logic implementation
- ✅ Block-height based timing mechanisms
- ✅ Safe STX transfer handling
- ✅ User-specific data management
- ✅ Public execution with private ownership

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

MIT License

## 🙏 Acknowledgments

Built for the Stacks blockchain ecosystem with ❤️

---

**Happy DCA'ing! 📈**
