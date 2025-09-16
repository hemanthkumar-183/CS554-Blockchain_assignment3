# 🎲 Lottery Problem – Assignment 3

## 📌 Problem Statement
Alice, Bob, and Oscar want to play a fair lottery game on the Sepolia blockchain without trusting each other.  
Each deposits **0.01 SepoliaETH**. After all three deposits, the contract selects a winner randomly.  
The winner receives the total prize of **0.03 SepoliaETH**.

---

## ⚡ How the Contract Works

### 1. Initialization
- The contract is deployed with the addresses of Alice, Bob, and Oscar.
- The ticket price is fixed at **0.01 ETH**.

### 2. Deposit Phase
- Each player must call `deposit()`.
- Rules enforced:
  - Only Alice, Bob, or Oscar can deposit.
  - Each must send exactly **0.01 ETH**.
  - Each player can deposit only once.
- When all three deposits are received, the contract automatically triggers the winner selection.

### 3. Winner Selection
- The internal function `_selectWinner()` is called.
- A pseudo-random number is generated using:
  ```solidity
  uint256 random = uint256(
      keccak256(abi.encodePacked(block.timestamp, block.prevrandao, alice, bob, oscar))
  ) % 3;
