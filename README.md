

# README.md

# Automated Task Runner – Flare Network (Coston2)

## **Contract Address**
`0xf8f6fd0d9FdEF421B40444bD6AcA73ff0f88dc43`  
Explorer link: https://coston2-explorer.flare.network/address/0xf8f6fd0d9FdEF421B40444bD6AcA73ff0f88dc43

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/509571f6-af83-4b05-82d2-a7a7810a6175" />


---
npm
## **Project Description**

This project provides a frontend interface and TypeScript integration for interacting with a Flare Network smart contract deployed on Coston2.  
The contract exposes automated task execution functionalities—designed for periodic, scheduled, or automated on-chain operations.

This repository includes:
- A contract abstraction (`lib/contract.ts`)
- A React hook for interacting with the contract (`hooks/useContract.ts`)
- A sample UI integration (`components/sample.tsx`)
- Wallet-gated interaction using Wagmi + viem
- Full loading, transaction, and error state handling

The app allows users to read real-time contract metrics and manually trigger automated tasks directly from the UI.

---

## **Features**

### **Smart Contract Interaction**
- Read contract values:
  - `INTERVAL` – the required delay between executions
  - `lastExecuted` – timestamp of the last run
  - `timeLeft` – seconds remaining before next eligible execution
- Write function:
  - `runTask()` – triggers the automated task

### **Frontend Features**
- Wallet connect gating (requires user wallet to access interaction panel)
- Real-time contract data updates
- Transaction lifecycle feedback:
  - Pending
  - Confirming
  - Confirmed
  - Error handling
- Clean and minimal UI built with React + Tailwind

### **Developer-Focused Structure**
- Modular contract ABI loader
- Fully typed TypeScript hook for contract IO
- Easy to embed into any Wagmi-based app

---

## **How This Project Solves a Problem**

Many blockchain applications rely on **scheduled or periodic operations**, such as:
- Automated indexing
- Regular on-chain updates
- Timed reward distribution
- Maintenance or cron-like tasks
- Automated monitoring systems

However, manual interactions are often required due to:
- Gas constraints
- External triggers not running automatically
- Network-specific workflow limitations

This project provides a **clear, simple interface** to manually trigger such tasks and monitor cooldown windows with:
- Accurate timestamp readouts
- Validation of task availability via `timeLeft`
- Immediate execution through `runTask()`

### **Use Cases**
- Developers testing task automation logic on Flare Coston2
- dApps requiring user-triggered cron-like operations
- Dashboard integrations for automation services
- Demonstration of Flare contract interaction patterns

### **Benefits**
- Saves development time with prebuilt components
- Ensures accurate real-time contract state visibility
- Helps debug automation workflows before full production deployment
- Provides a reusable, extensible code base for future task automation UIs

---

This project provides a foundation for building automated workflows on the Flare Network while giving developers a simple, powerful interface for task execution and monitoring.


