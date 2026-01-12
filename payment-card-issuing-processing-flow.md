# Payment Card Issuing & Transaction Processing Architecture

> **Industry Standard Reference Architecture**
> Aligned with ISO 8583, PCI-DSS, EMVCo specifications, and payment network (Visa, Mastercard) operational guidelines.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Key Participants](#key-participants)
- [Part 1: Card Issuing Flow](#part-1-card-issuing-flow)
  - [Program Setup Architecture](#program-setup-architecture)
  - [Card Issuance Flow](#card-issuance-flow)
  - [Card Lifecycle States](#card-lifecycle-states)
- [Part 2: Payment Transaction Flow](#part-2-payment-transaction-flow)
  - [Authorization Flow (Real-time)](#authorization-flow-real-time)
  - [Clearing & Settlement Flow (Batch)](#clearing--settlement-flow-batch)
  - [Complete Transaction Lifecycle](#complete-transaction-lifecycle)
- [Part 3: Fund Flow Architecture](#part-3-fund-flow-architecture)
  - [FBO Account Structure](#fbo-account-structure)
  - [Settlement Fund Movement](#settlement-fund-movement)
- [Part 4: Technical Message Flow](#part-4-technical-message-flow)
  - [ISO 8583 Message Types](#iso-8583-message-types)
  - [Authorization Request/Response](#authorization-requestresponse)
- [Part 5: Security & Compliance Architecture](#part-5-security--compliance-architecture)
- [Glossary](#glossary)
- [References](#references)

---

## Executive Summary

This document describes the complete architecture for **card issuing** and **payment transaction processing** in modern payment systems. It covers:

1. **Card Issuing** — How cards are created, provisioned, and activated
2. **Authorization** — Real-time transaction approval (2-3 seconds)
3. **Clearing** — Batch exchange of transaction details between banks
4. **Settlement** — Actual movement of funds between financial institutions

---

## Key Participants

```mermaid
graph TB
    subgraph "Cardholder Side"
        CH[("👤 Cardholder")]
    end

    subgraph "Merchant Side"
        M[("🏪 Merchant")]
        POS["POS Terminal /<br/>Payment Gateway"]
        ACQ["Acquiring Bank<br/>(Merchant Bank)"]
        AP["Acquiring Processor"]
    end

    subgraph "Network"
        NW["Card Network<br/>(Visa / Mastercard)"]
    end

    subgraph "Issuer Side"
        IP["Issuing Processor<br/>(e.g., Marqeta, Highnote)"]
        ISS["Issuing Bank<br/>(BIN Sponsor)"]
        FBO["FBO Account<br/>(For Benefit Of)"]
        PM["Program Manager<br/>(Fintech)"]
    end

    CH -->|"Uses Card"| M
    M --> POS
    POS --> ACQ
    ACQ --> AP
    AP <-->|"ISO 8583"| NW
    NW <-->|"ISO 8583"| IP
    IP --> ISS
    ISS --> FBO
    PM -.->|"Manages Program"| IP

    style NW fill:#1a73e8,color:#fff
    style ISS fill:#34a853,color:#fff
    style ACQ fill:#ea4335,color:#fff
    style FBO fill:#fbbc04,color:#000
```

### Participant Definitions

| Participant | Role | Examples |
|-------------|------|----------|
| **Cardholder** | End consumer who uses the payment card | Individual, Business |
| **Merchant** | Business accepting card payments | Amazon, Starbucks, Local Store |
| **Acquiring Bank** | Merchant's bank; receives card payments on behalf of merchant | Chase Paymentech, Worldpay |
| **Acquiring Processor** | Technical processor handling merchant transactions | Fiserv, FIS, Global Payments |
| **Card Network** | Routes transactions between acquirer and issuer | Visa, Mastercard, Amex, Discover |
| **Issuing Processor** | Technical platform that processes issuer transactions | Marqeta, Highnote, Galileo, i2c |
| **Issuing Bank** | Bank that issues the card; holds the BIN | Sutton Bank, Celtic Bank, Cross River |
| **FBO Account** | Pooled account holding cardholder funds at issuing bank | "For Benefit Of" account |
| **Program Manager** | Fintech company managing the card program | Chime, Cash App, Brex |

---

## Part 1: Card Issuing Flow

### Program Setup Architecture

Before any cards can be issued, the card program must be established:

```mermaid
flowchart TB
    subgraph "Program Setup Phase"
        A[Program Manager<br/>Fintech] -->|"1. Partnership Agreement"| B[Issuing Bank<br/>BIN Sponsor]
        B -->|"2. BIN Allocation"| C[Card Network<br/>Visa/MC]
        C -->|"3. BIN Range Assigned"| B
        B -->|"4. Processing Agreement"| D[Issuing Processor]
        D -->|"5. Technical Integration"| E[Program Configuration]
    end

    subgraph "Program Configuration"
        E --> F[Card Product Design]
        E --> G[Risk Rules Setup]
        E --> H[Fee Structure]
        E --> I[FBO Account Setup]
        E --> J[Webhook Configuration]
    end

    subgraph "Card Product Components"
        F --> F1[Physical Card Design]
        F --> F2[Virtual Card Config]
        F --> F3[Tokenization Setup]
        F --> F4[Spending Controls]
    end

    style A fill:#4285f4,color:#fff
    style B fill:#34a853,color:#fff
    style C fill:#1a73e8,color:#fff
    style D fill:#ea4335,color:#fff
```

### BIN Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    CARD NUMBER (PAN) STRUCTURE                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   4 1 4 7  3 2 0 0  1 2 3 4  5 6 7 8                            │
│   ├─────┤  ├───────────────────────┤  ├┤                        │
│   │ BIN │  │    Account Number     │  ││                        │
│   │     │  │                       │  │└─ Check Digit (Luhn)    │
│   │     │  │                       │  │                         │
│   │     │  └───────────────────────┘  │                         │
│   │     │                             │                         │
│   │     └─ Identifies Issuing Bank    │                         │
│   │        & Card Program             │                         │
│   │                                   │                         │
│   └─ Network Identifier               │                         │
│      4 = Visa                         │                         │
│      5 = Mastercard                   │                         │
│      3 = Amex                         │                         │
│                                       │                         │
└─────────────────────────────────────────────────────────────────┘
```

### Card Issuance Flow

```mermaid
sequenceDiagram
    autonumber
    participant User as 👤 Cardholder
    participant App as 📱 Fintech App
    participant PM as Program Manager
    participant IP as Issuing Processor
    participant IB as Issuing Bank
    participant FBO as FBO Account
    participant NW as Card Network
    participant Vendor as Card Manufacturer

    rect rgb(230, 245, 255)
        Note over User,Vendor: Phase 1: Account Creation & KYC
        User->>App: Sign up request
        App->>PM: Create account
        PM->>PM: KYC/AML verification
        PM->>IP: Create cardholder profile
        IP->>IB: Register cardholder
        IB-->>IP: Cardholder ID assigned
        IP-->>PM: Profile created
    end

    rect rgb(255, 243, 224)
        Note over User,Vendor: Phase 2: Card Creation
        PM->>IP: Request card issuance
        IP->>IP: Generate PAN (Card Number)
        IP->>IP: Generate CVV2
        IP->>IP: Set expiration date
        IP->>NW: Register card token
        NW-->>IP: Token assigned
        IP->>IB: Card registered
        IB-->>IP: Card active in BIN table
        IP-->>PM: Card details (encrypted)
    end

    rect rgb(232, 245, 233)
        Note over User,Vendor: Phase 3: Card Delivery
        alt Virtual Card
            PM->>App: Send virtual card details
            App->>User: Display card in app
        else Physical Card
            IP->>Vendor: Card production request
            Vendor->>Vendor: Print & emboss card
            Vendor->>User: Ship physical card
            User->>App: Activate card (last 4 + CVV)
            App->>IP: Activate card
        end
    end

    rect rgb(252, 228, 236)
        Note over User,Vendor: Phase 4: Funding
        User->>App: Add funds / Link bank
        App->>PM: Initiate funding
        PM->>FBO: ACH/Wire transfer
        FBO->>FBO: Credit user's ledger
        IP->>IP: Update available balance
        IP-->>App: Balance updated
        App-->>User: Funds available ✓
    end
```

### Card Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> Created: Card Generated

    Created --> Inactive: Awaiting Activation
    Inactive --> Active: User Activates

    Active --> Suspended: Temporary Hold
    Suspended --> Active: Reactivate

    Active --> Blocked: Fraud/Lost/Stolen
    Suspended --> Blocked: Confirmed Fraud

    Active --> Expired: Expiration Date Reached
    Blocked --> Terminated: Permanent Close
    Expired --> Terminated: No Renewal

    Active --> Terminated: Account Closed

    Terminated --> [*]

    note right of Active
        Card can process transactions
        - Authorizations allowed
        - PIN changes allowed
        - Limits apply
    end note

    note right of Blocked
        No transactions allowed
        - Fraud investigation
        - Lost/stolen report
        - Compliance hold
    end note

    note right of Suspended
        Temporary restriction
        - User-initiated lock
        - Suspicious activity
        - Pending verification
    end note
```

---

## Part 2: Payment Transaction Flow

### Authorization Flow (Real-time)

This is the **real-time** flow that occurs when a cardholder makes a purchase. The entire process completes in **2-3 seconds**.

```mermaid
sequenceDiagram
    autonumber
    participant CH as 👤 Cardholder
    participant M as 🏪 Merchant<br/>POS/Gateway
    participant AP as Acquiring<br/>Processor
    participant ACQ as Acquiring<br/>Bank
    participant NW as 🌐 Card Network<br/>(Visa/MC)
    participant IP as Issuing<br/>Processor
    participant ISS as Issuing<br/>Bank
    participant FBO as FBO<br/>Account

    rect rgb(240, 248, 255)
        Note over CH,FBO: Authorization Request Flow (≈1-1.5 seconds)
        CH->>M: Present card (Tap/Swipe/Insert/Online)
        M->>M: Capture card data
        M->>AP: Authorization request
        AP->>AP: Validate merchant
        AP->>NW: ISO 8583 (0100)

        Note over NW: Network routes based on BIN
        NW->>NW: BIN lookup → Route to Issuer
        NW->>IP: Forward auth request
    end

    rect rgb(255, 248, 240)
        Note over CH,FBO: Issuer Decision (≈0.5-1 second)
        IP->>IP: Parse ISO 8583 message
        IP->>FBO: Check available balance
        FBO-->>IP: Balance: $500

        IP->>IP: Risk & Fraud Checks
        Note over IP: • Velocity checks<br/>• Geo-location<br/>• MCC restrictions<br/>• Spending limits

        IP->>ISS: Approve/Decline decision
        ISS-->>IP: Decision confirmed

        alt Approved
            IP->>FBO: Place authorization hold
            FBO-->>IP: Hold placed: $50
        end
    end

    rect rgb(240, 255, 240)
        Note over CH,FBO: Authorization Response Flow (≈0.5 seconds)
        IP->>NW: ISO 8583 (0110) Response
        Note over IP: Response Code:<br/>00 = Approved<br/>51 = Insufficient Funds<br/>05 = Do Not Honor
        NW->>AP: Forward response
        AP->>M: Auth response + Auth Code
        M->>CH: Transaction result

        Note over CH: "APPROVED" ✓<br/>Auth Code: 123456
    end
```

### Authorization Hold vs. Available Balance

```
┌─────────────────────────────────────────────────────────────────┐
│                    BALANCE MANAGEMENT                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Ledger Balance (Actual funds in FBO):        $1,000.00        │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  Authorization Holds (Pending)                          │   │
│   │  ├─ Gas Station (Est. $100)        -$100.00            │   │
│   │  ├─ Restaurant (Tip pending)        -$45.00            │   │
│   │  └─ Online Order (Processing)       -$75.00            │   │
│   │                                     ─────────           │   │
│   │  Total Holds:                       -$220.00            │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   Available Balance (Ledger - Holds):          $780.00          │
│                                                                  │
│   ─────────────────────────────────────────────────────────────  │
│   Note: Holds typically expire after 7-30 days if not cleared   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Clearing & Settlement Flow (Batch)

Clearing and settlement occur in **batch** at the end of each business day, typically through the card network.

```mermaid
sequenceDiagram
    autonumber
    participant M as 🏪 Merchant
    participant AP as Acquiring<br/>Processor
    participant ACQ as Acquiring<br/>Bank
    participant NW as 🌐 Card Network
    participant IP as Issuing<br/>Processor
    participant ISS as Issuing<br/>Bank
    participant FBO as FBO Account

    rect rgb(255, 250, 240)
        Note over M,FBO: End of Day Batch Capture (T+0 Evening)
        M->>M: Close batch
        M->>AP: Submit settlement file
        Note over M: Contains all day's<br/>transactions with<br/>final amounts
        AP->>AP: Validate & format
        AP->>NW: TC (Transaction Clearing) file
    end

    rect rgb(240, 255, 250)
        Note over M,FBO: Network Clearing (T+0 Night)
        NW->>NW: Match auths to captures
        NW->>NW: Calculate interchange fees
        NW->>NW: Calculate network fees

        Note over NW: Fee Breakdown Example ($100 txn):<br/>Interchange: $1.80 (1.8%)<br/>Network Fee: $0.10 (0.1%)<br/>Merchant receives: $98.10

        NW->>IP: Clearing file (TCR)
        NW->>ACQ: Settlement totals
    end

    rect rgb(250, 240, 255)
        Note over M,FBO: Issuer Processing (T+1 Morning)
        IP->>IP: Match to original auth
        IP->>IP: Release auth hold
        IP->>FBO: Post actual debit
        FBO-->>IP: Ledger updated

        Note over IP: If clearing amount differs:<br/>• Less: Release excess hold<br/>• More: Post adjustment
    end

    rect rgb(255, 245, 238)
        Note over M,FBO: Settlement (T+1 to T+2)
        NW->>ISS: Net settlement obligation
        ISS->>NW: Wire transfer (net amount)
        NW->>ACQ: Credit acquiring bank
        ACQ->>M: Deposit to merchant account

        Note over M: Merchant receives:<br/>Transaction amount<br/>minus fees
    end
```

### Complete Transaction Lifecycle

```mermaid
flowchart TB
    subgraph "T+0 (Transaction Day)"
        A["🛒 Purchase Made<br/>10:30 AM"] --> B["⚡ Authorization<br/>2-3 seconds"]
        B --> C{"Approved?"}
        C -->|Yes| D["🔒 Hold Placed<br/>Available balance reduced"]
        C -->|No| E["❌ Declined<br/>Transaction rejected"]
        D --> F["📦 Goods/Services<br/>Delivered"]
        F --> G["🌙 Batch Close<br/>End of business day"]
    end

    subgraph "T+0 to T+1 (Overnight)"
        G --> H["📤 Clearing Files<br/>Submitted to network"]
        H --> I["🔄 Network Processing<br/>Match & calculate fees"]
        I --> J["📥 Clearing to Issuer<br/>Final transaction details"]
    end

    subgraph "T+1 (Next Business Day)"
        J --> K["✓ Hold Released<br/>Auth hold removed"]
        K --> L["💳 Actual Debit<br/>Posted to account"]
        L --> M["📊 Statement Update<br/>Transaction visible"]
    end

    subgraph "T+1 to T+2 (Settlement)"
        I --> N["💰 Net Settlement<br/>Calculated by network"]
        N --> O["🏦 Issuer Pays Network<br/>Wire transfer"]
        O --> P["🏦 Network Pays Acquirer<br/>Less network fees"]
        P --> Q["💵 Merchant Funded<br/>Less interchange & fees"]
    end

    style A fill:#e3f2fd
    style B fill:#fff3e0
    style D fill:#e8f5e9
    style L fill:#fce4ec
    style Q fill:#f3e5f5
```

---

## Part 3: Fund Flow Architecture

### FBO Account Structure

```mermaid
flowchart TB
    subgraph "Issuing Bank"
        FBO["FBO Master Account<br/>For Benefit Of: Program Manager<br/>━━━━━━━━━━━━━━━━━━━━━━<br/>Total Balance: $10,000,000"]

        subgraph "Virtual Ledgers (Sub-accounts)"
            L1["User A Ledger<br/>Balance: $500"]
            L2["User B Ledger<br/>Balance: $1,200"]
            L3["User C Ledger<br/>Balance: $350"]
            L4["... 100,000 users"]
            LR["Reserve Account<br/>Balance: $50,000"]
        end

        FBO --> L1
        FBO --> L2
        FBO --> L3
        FBO --> L4
        FBO --> LR
    end

    subgraph "Funding Sources"
        ACH["ACH Transfer"]
        WIRE["Wire Transfer"]
        CARD["Card Load"]
        DD["Direct Deposit"]
    end

    ACH --> FBO
    WIRE --> FBO
    CARD --> FBO
    DD --> FBO

    subgraph "Outflows"
        TXN["Card Transactions"]
        ATM["ATM Withdrawals"]
        TRANS["Account Transfers"]
        REFUND["Refunds"]
    end

    FBO --> TXN
    FBO --> ATM
    FBO --> TRANS
    FBO --> REFUND

    style FBO fill:#4caf50,color:#fff
    style L1 fill:#81c784
    style L2 fill:#81c784
    style L3 fill:#81c784
    style LR fill:#ffb74d
```

### Settlement Fund Movement

```mermaid
flowchart LR
    subgraph "Day 1 Transactions"
        T1["Txn 1: $50"]
        T2["Txn 2: $100"]
        T3["Txn 3: $75"]
    end

    subgraph "Issuing Side"
        FBO["FBO Account<br/>Issuing Bank"]
        ISS["Issuing Bank<br/>Settlement Account"]
    end

    subgraph "Network"
        NW["Card Network<br/>Settlement System"]
        NWA["Network Account<br/>at Fed/Clearing Bank"]
    end

    subgraph "Acquiring Side"
        ACQ["Acquiring Bank<br/>Settlement Account"]
        MA["Merchant Account"]
    end

    T1 & T2 & T3 -->|"Sum: $225"| FBO
    FBO -->|"1. Debit ledgers"| ISS
    ISS -->|"2. Wire $225<br/>(less interchange)"| NWA
    NWA -->|"3. Net settlement<br/>$225 - fees"| ACQ
    ACQ -->|"4. Credit merchant<br/>$225 - all fees"| MA

    style FBO fill:#4caf50,color:#fff
    style NW fill:#2196f3,color:#fff
    style ISS fill:#4caf50,color:#fff
    style ACQ fill:#f44336,color:#fff
```

### Fee Distribution Example

```
┌─────────────────────────────────────────────────────────────────┐
│              TRANSACTION FEE BREAKDOWN ($100 Purchase)           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Transaction Amount:                              $100.00        │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  INTERCHANGE FEE (to Issuer)                            │    │
│  │  Rate: 1.80% + $0.10                                    │    │
│  │  Amount: $1.90                                          │    │
│  │  Split:                                                 │    │
│  │    • Issuing Bank: $0.50 (BIN sponsor fee)             │    │
│  │    • Program Manager: $0.80 (revenue share)            │    │
│  │    • Issuing Processor: $0.60 (processing fee)         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  NETWORK FEES (to Visa/Mastercard)                      │    │
│  │  Assessment: 0.13%                           $0.13      │    │
│  │  Network Access Fee:                         $0.02      │    │
│  │  Total Network Fee:                          $0.15      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  ACQUIRER FEES (Merchant's cost)                        │    │
│  │  Processor Fee: 0.10%                        $0.10      │    │
│  │  Acquirer Markup: 0.15%                      $0.15      │    │
│  │  Total Acquirer Fee:                         $0.25      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ═══════════════════════════════════════════════════════════    │
│  TOTAL FEES:                                      $2.30         │
│  MERCHANT NET:                                   $97.70         │
│  ═══════════════════════════════════════════════════════════    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 4: Technical Message Flow

### ISO 8583 Message Types

| MTI | Message Type | Direction | Purpose |
|-----|--------------|-----------|---------|
| 0100 | Authorization Request | Acquirer → Issuer | Request to approve transaction |
| 0110 | Authorization Response | Issuer → Acquirer | Approval/decline decision |
| 0120 | Authorization Advice | Acquirer → Issuer | Confirm auth was used |
| 0200 | Financial Request | Acquirer → Issuer | Combined auth + capture |
| 0210 | Financial Response | Issuer → Acquirer | Response to financial request |
| 0400 | Reversal Request | Acquirer → Issuer | Cancel/reverse transaction |
| 0410 | Reversal Response | Issuer → Acquirer | Confirm reversal |
| 0420 | Reversal Advice | Acquirer → Issuer | Advise of reversal |
| 0800 | Network Management | Either | Echo test, key exchange |
| 0810 | Network Response | Either | Response to network message |

### Authorization Request/Response

```mermaid
flowchart LR
    subgraph "ISO 8583 Authorization Request (0100)"
        REQ["<b>Key Fields</b><br/>━━━━━━━━━━━━━━━━<br/>DE2: PAN (Card Number)<br/>DE3: Processing Code<br/>DE4: Transaction Amount<br/>DE7: Transmission DateTime<br/>DE11: STAN (Trace Number)<br/>DE14: Expiration Date<br/>DE18: Merchant Category Code<br/>DE22: POS Entry Mode<br/>DE35: Track 2 Data<br/>DE37: Retrieval Ref Number<br/>DE41: Terminal ID<br/>DE42: Merchant ID<br/>DE43: Merchant Name/Location<br/>DE49: Currency Code<br/>DE52: PIN Block (if present)<br/>DE55: EMV Chip Data"]
    end

    subgraph "ISO 8583 Authorization Response (0110)"
        RES["<b>Key Fields</b><br/>━━━━━━━━━━━━━━━━<br/>DE2: PAN<br/>DE4: Transaction Amount<br/>DE11: STAN<br/>DE37: Retrieval Ref Number<br/>DE38: Authorization Code<br/>DE39: Response Code<br/>DE44: Additional Response Data<br/>DE55: EMV Response Data"]
    end

    REQ -->|"Network Routing"| RES
```

### Common Response Codes (DE39)

| Code | Meaning | Action |
|------|---------|--------|
| 00 | Approved | Transaction successful |
| 01 | Refer to issuer | Call bank for approval |
| 05 | Do not honor | Generic decline |
| 12 | Invalid transaction | Transaction type not allowed |
| 13 | Invalid amount | Amount exceeds limits |
| 14 | Invalid card number | Card number check failed |
| 41 | Lost card | Card reported lost |
| 43 | Stolen card | Card reported stolen |
| 51 | Insufficient funds | Not enough balance |
| 54 | Expired card | Card past expiration |
| 55 | Incorrect PIN | PIN validation failed |
| 57 | Transaction not permitted | Card restrictions |
| 61 | Exceeds withdrawal limit | Over daily/txn limit |
| 65 | Exceeds withdrawal frequency | Too many transactions |
| 91 | Issuer unavailable | Timeout or system down |

---

## Part 5: Security & Compliance Architecture

```mermaid
flowchart TB
    subgraph "Data Security Layers"
        subgraph "Network Level"
            TLS["TLS 1.3 Encryption"]
            VPN["Private VPN Tunnels"]
            FW["Firewall & WAF"]
        end

        subgraph "Data Level"
            TOK["Tokenization<br/>(PAN → Token)"]
            ENC["AES-256 Encryption<br/>at Rest"]
            HSM["Hardware Security Module<br/>(Key Management)"]
        end

        subgraph "Application Level"
            P2PE["Point-to-Point Encryption"]
            EMV["EMV Chip + Cryptogram"]
            CVV["Dynamic CVV2"]
        end
    end

    subgraph "Compliance Standards"
        PCI["PCI-DSS<br/>Level 1"]
        SOC["SOC 2<br/>Type II"]
        BSA["BSA/AML<br/>Compliance"]
        OFAC["OFAC<br/>Screening"]
    end

    subgraph "Fraud Prevention"
        VEL["Velocity Checks"]
        GEO["Geo-Location"]
        ML["ML Risk Scoring"]
        RULES["Rule Engine<br/>(HRL)"]
        _3DS["3D Secure 2.0"]
    end

    TLS --> TOK
    TOK --> P2PE
    PCI --> HSM
    VEL --> RULES
    ML --> RULES

    style PCI fill:#d32f2f,color:#fff
    style HSM fill:#1976d2,color:#fff
    style EMV fill:#388e3c,color:#fff
```

### Tokenization Flow

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant App as 📱 App
    participant TSP as Token Service Provider
    participant NW as Card Network
    participant ISS as Issuer

    User->>App: Add card to wallet
    App->>TSP: Request tokenization
    TSP->>NW: Token provisioning request
    NW->>ISS: Validate card + ID&V
    ISS-->>NW: Card verified
    NW->>NW: Generate token
    NW-->>TSP: Token + cryptogram
    TSP-->>App: Provision token
    App-->>User: Card added ✓

    Note over App,NW: Token replaces PAN<br/>4147320012345678 → 4900123456789012

    rect rgb(255, 243, 224)
        Note over User,ISS: Transaction with Token
        User->>App: Make payment
        App->>NW: Send token + cryptogram
        NW->>NW: Detokenize → Real PAN
        NW->>ISS: Forward with real PAN
        ISS-->>NW: Approved
        NW-->>App: Token response
    end
```

---

## Glossary

| Term | Definition |
|------|------------|
| **ACH** | Automated Clearing House - US bank-to-bank transfer network |
| **Acquirer** | Bank that processes card transactions on behalf of merchants |
| **Authorization** | Real-time approval/decline decision for a transaction |
| **BIN** | Bank Identification Number - first 6-8 digits of card number |
| **Capture** | Merchant's request to collect previously authorized funds |
| **Clearing** | Batch exchange of transaction details between banks |
| **CVV/CVV2** | Card Verification Value - 3-digit security code |
| **EMV** | Europay-Mastercard-Visa chip card standard |
| **FBO** | For Benefit Of - pooled account structure |
| **Interchange** | Fee paid by acquirer to issuer for each transaction |
| **ISO 8583** | International standard for financial transaction messages |
| **Issuer** | Bank that issues cards to cardholders |
| **JIT Funding** | Just-In-Time funding - real-time balance check and fund |
| **MCC** | Merchant Category Code - 4-digit classification |
| **MTI** | Message Type Indicator - identifies ISO 8583 message type |
| **PAN** | Primary Account Number - full card number |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **POS** | Point of Sale - merchant terminal |
| **Settlement** | Actual transfer of funds between financial institutions |
| **Token** | Substitute value replacing sensitive card data |

---

## References

### Industry Standards
- [ISO 8583 Financial Transaction Card Originated Messages](https://www.iso.org/standard/31628.html)
- [PCI Data Security Standard (PCI DSS)](https://www.pcisecuritystandards.org/)
- [EMVCo Specifications](https://www.emvco.com/emv-technologies/emv-contact-chip/)

### Card Network Documentation
- [Visa Core Rules and Visa Product and Service Rules](https://usa.visa.com/support/merchant/library/visa-rules-public.html)
- [Mastercard Rules](https://www.mastercard.us/en-us/business/overview/support/rules.html)

### Issuing Processor References
- [Marqeta Developer Documentation](https://www.marqeta.com/docs/developer-guides)
- [Highnote API Documentation](https://highnote.com/docs)
- [Galileo Processing Documentation](https://docs.galileo-ft.com/)

### Regulatory Compliance
- [FFIEC Bank Secrecy Act/Anti-Money Laundering Manual](https://bsaaml.ffiec.gov/)
- [OFAC Sanctions Programs](https://ofac.treasury.gov/sanctions-programs-and-country-information)

---

> **Document Version:** 1.0
> **Last Updated:** January 2026
> **Classification:** Industry Reference Architecture
