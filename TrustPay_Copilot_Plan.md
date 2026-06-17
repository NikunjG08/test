# TrustPay Copilot

## 21. Frontend Plan — React Dashboard

### Goal
Create a clean dashboard where users can create escrow deals, connect wallets, track payment status, and approve or reject milestones.

### Main Screens

#### 1. Landing / Login Screen
**Purpose:** Allow users to sign in and connect their crypto wallet.

**Features:**
- Login / signup button
- Wallet connect button
- Short explanation of TrustPay Copilot
- Role selection: Buyer or Seller

---

#### 2. Dashboard Screen
**Purpose:** Give users an overview of all escrow deals.

**Features:**
- List of active deals
- Deal status cards
- Total funds locked
- Pending approvals
- Risk alerts from AI engine

**Statuses:**
- Awaiting deposit
- Funds locked
- Milestone pending
- Approved
- Released
- Refunded

---

#### 3. Create Escrow Deal Screen
**Purpose:** Allow a business user to create a new escrow agreement.

**Fields:**
- Buyer wallet address
- Seller wallet address
- Deal title
- Contract description
- Milestone name
- Milestone amount
- Due date
- Upload contract document

**Methods:**
- `createDeal()`
- `uploadContract()`
- `hashDocument()`
- `submitDealToBackend()`

---

#### 4. Deal Details Screen
**Purpose:** Show all details about one escrow deal.

**Features:**
- Buyer and seller information
- Amount deposited
- Contract document hash
- AI fraud score
- Risk explanation
- Milestone status
- Blockchain transaction history

**Methods:**
- `getDealById()`
- `getPaymentStatus()`
- `getRiskScore()`
- `getBlockchainEvents()`

---

#### 5. Payment / Deposit Screen
**Purpose:** Allow the buyer to deposit stablecoin into the smart contract.

**Features:**
- Show required deposit amount
- Connect wallet
- Confirm blockchain transaction
- Show transaction hash

**Methods:**
- `connectWallet()`
- `depositFunds()`
- `confirmTransaction()`

---

#### 6. Milestone Approval Screen
**Purpose:** Allow the buyer to approve or reject completed work.

**Features:**
- Seller completion note
- Uploaded proof of work
- AI risk warning
- Approve milestone button
- Reject milestone button

**Methods:**
- `approveMilestone()`
- `rejectMilestone()`
- `releaseFunds()`
- `requestRefund()`

---

## 2. Backend Plan — Node.js API

### Goal
Build the main server that handles users, escrow deals, notifications, document metadata, and communication between React, Python, and blockchain.

### User Accounts
**API Routes**
- `POST /auth/register`
- `POST /auth/login`
- `GET /users/:id`
- `PUT /users/:id/wallet`

**Stored Data**
- User ID
- Name
- Email
- Role
- Wallet address

### Deal Management
**API Routes**
- `POST /deals`
- `GET /deals`
- `GET /deals/:id`
- `PUT /deals/:id/status`
- `POST /deals/:id/milestones`

### Notifications
**Examples**
- Deal created
- Funds deposited
- Milestone submitted
- Milestone approved
- Payment released
- Refund requested

### Smart Contract Interaction
**Methods**
- `createEscrowContract()`
- `getEscrowStatus()`
- `storeDocumentHash()`
- `releasePayment()`
- `refundPayment()`

---

## 3. Python AI / Risk Engine Plan

### Goal
Build an AI service that analyzes escrow deals for fraud, contract risk, and unusual transaction behavior.

### Fraud Score
**Method:** `calculateFraudScore()`

**Inputs**
- Deal amount
- User history
- Wallet history
- Contract text
- Transaction behavior

### Transaction Anomaly Detection
**Method:** `detectAnomaly()`

### Contract Summary
**Method:** `summarizeContract()`

### Risk Explanation
**Method:** `generateRiskExplanation()`

Example:
> This deal is medium risk because the wallet is new, the payment amount is high, and the contract has vague milestone terms.

---

## 4. Blockchain / Smart Contract Plan

### Goal
Create an on-chain escrow contract that safely locks, releases, or refunds funds based on milestone approval.

### Smart Contract Functions
- `deposit()`
- `lockFunds()`
- `storeDocumentHash(bytes32 hash)`
- `releaseFunds()`
- `refundFunds()`
- `createMilestone()`
- `approveMilestone()`
- `releaseMilestonePayment()`

---

## 5. Cryptography Plan

### Goal
Use cryptographic methods to make the platform secure and verifiable.

### Features
#### Wallet Signatures
- `verifyWalletSignature()`

#### Document Hashing
- `generateDocumentHash()`

#### Digital Signature Verification
- `verifyDigitalSignature()`

#### Public / Private Key Basics
- Wallet ownership
- Key pairs
- Signing and verification

---

## 6. Final Demo Flow

1. Business user creates a new escrow deal.
2. Buyer connects wallet.
3. Buyer deposits stablecoin into smart contract.
4. Contract document hash is stored on-chain.
5. Python AI engine generates fraud score and risk explanation.
6. Seller marks milestone as complete.
7. Buyer reviews milestone in React dashboard.
8. Buyer approves milestone.
9. Smart contract automatically releases payment to seller.
10. Dashboard updates payment status.
