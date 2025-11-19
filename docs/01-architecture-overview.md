# Architecture Overview

## Table of Contents
- [Introduction](#introduction)
- [Design Philosophy](#design-philosophy)
- [High-Level Architecture](#high-level-architecture)
- [Core Principles](#core-principles)
- [Layer Architecture](#layer-architecture)
- [Module Organization](#module-organization)

## Introduction

The `@jhseong7/wallet-connector` library is a **multi-chain wallet abstraction layer** designed to provide a unified, type-safe interface for interacting with various blockchain wallets across different chains (Ethereum, Klaytn, Polygon, etc.).

### Key Features
- 🔌 **10+ Wallet Integrations**: Metamask, Kaikas, Klip, Coinbase, WalletConnect, and more
- ⛓️ **Multi-Chain Support**: Ethereum, Klaytn, Polygon, Arbitrum, Optimism
- 🎯 **Unified API**: Same interface regardless of wallet or chain
- 🔄 **Auto-Reconnect**: Session-based automatic wallet restoration
- 📡 **Event-Driven**: Comprehensive event system for state changes
- 🛡️ **Type-Safe**: Full TypeScript support with strong typing
- 🏗️ **Extensible**: Easy to add new wallets and chains

### Library Statistics
```
Total Code:        ~1,368 lines of TypeScript
Connectors:        10 wallet implementations
Supported Chains:  5 chain types
Event Types:       14 different events
Design Patterns:   9+ architectural patterns
```

## Design Philosophy

The library is built on **four fundamental principles**:

### 1. **Abstraction over Implementation**
```
┌─────────────────────────────────────────────────┐
│           Application Layer                     │
│  (Your DApp doesn't care which wallet is used) │
└─────────────────┬───────────────────────────────┘
                  │ Unified Interface
                  ▼
┌─────────────────────────────────────────────────┐
│         Wallet Connector Layer                  │
│    (IWalletConnector interface)                 │
└─────────────┬───────────────────────────────────┘
              │ Implementation Details Hidden
              ▼
┌───────────────────────────────────────────────────┐
│  Metamask  │  Kaikas  │  Klip  │  Coinbase │ ... │
│  (window.  │ (window. │ (REST  │ (Coinbase │     │
│  ethereum) │  klaytn) │  API)  │   SDK)    │     │
└───────────────────────────────────────────────────┘
```

**Why**: Different wallets have vastly different APIs, injection methods, and interaction patterns. Developers shouldn't need to learn 10+ different APIs.

### 2. **Single Responsibility Principle**

Each module has **one clear job**:

```
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  WalletManager   │  │ WalletSelector   │  │ EventListener    │
│                  │  │                  │  │                  │
│  Manages state   │  │  Creates wallet  │  │  Publishes       │
│  and lifecycle   │  │  instances       │  │  events          │
└──────────────────┘  └──────────────────┘  └──────────────────┘

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  Connector       │  │  Contract        │  │  Config          │
│                  │  │  Encoder         │  │                  │
│  Wallet-specific │  │  ABI encoding    │  │  Global          │
│  implementation  │  │  abstraction     │  │  configuration   │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

### 3. **Composition over Inheritance**

Interfaces are composed to add capabilities:

```typescript
// Base capability - all wallets can do this
interface IWalletConnector {
  activate()
  sign()
  sendTransaction()
}

// QR Code support - composed in
interface IQRConnector {
  qrCode: string
  setQrCodeSetCallback()
}

// Deep Link support - composed in
interface IDeepLinkConnector {
  deeplink: string
  setDeeplinkSetCallback()
}

// Extension support - composed in
interface IExtensionConnector {
  hasExtension()
  getInstallLink()
}

// Klip implements all interfaces it needs
class KlipConnector implements
  IWalletConnector,      // ✓ Base functionality
  IQRConnector,          // ✓ Has QR codes
  IDeepLinkConnector {   // ✓ Has deep links
  // ...
}
```

**Why**: Different wallets have different interaction methods. QR codes, browser extensions, mobile deep links - not all wallets support all methods. Composition allows flexible capability declaration.

### 4. **Event-Driven Architecture**

Components communicate through events, not direct coupling:

```
┌─────────────┐
│  Metamask   │ ──┐
│  Provider   │   │ Address Changed
└─────────────┘   │
                  ▼
┌─────────────────────────────┐
│  MetamaskConnector          │
│  (handles provider events)  │
└──────────────┬──────────────┘
               │ Notifies
               ▼
┌─────────────────────────────┐
│  WalletManager              │
│  (updates state)            │
└──────────────┬──────────────┘
               │ Emits
               ▼
┌─────────────────────────────┐
│  WalletEventListener        │
│  (broadcasts to all)        │
└──────────────┬──────────────┘
               │
               ├──► Listener 1 (UI Component)
               ├──► Listener 2 (Analytics)
               └──► Listener 3 (State Store)
```

**Why**: Decoupled components are easier to test, maintain, and extend.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        APP[Your DApp]
    end

    subgraph "API Layer"
        WM[WalletManager<br/>Singleton State Machine]
        WS[WalletSelector<br/>Factory]
        WE[WalletEventListener<br/>Event Bus]
        CFG[Config<br/>Global Settings]
    end

    subgraph "Connector Layer"
        BC1[Base Classes]
        EC[EthereumConnector]
        KC[KlaytnConnector]

        subgraph "Concrete Implementations"
            MM[MetamaskConnector]
            CB[CoinbaseConnector]
            KK[KaikasConnector]
            KL[KlipConnector]
            DC[DcentConnector]
            WC[WalletConnectConnector]
        end
    end

    subgraph "Provider Layer"
        WIN[window.ethereum]
        WINK[window.klaytn]
        API[REST APIs]
        SDK[Wallet SDKs]
    end

    subgraph "Blockchain Layer"
        ETH[Ethereum]
        KLAY[Klaytn]
        POLY[Polygon]
    end

    APP --> WM
    APP --> WS
    APP --> WE
    APP --> CFG

    WM --> WS
    WM --> WE

    WS --> MM
    WS --> CB
    WS --> KK
    WS --> KL
    WS --> DC
    WS --> WC

    MM --> EC
    CB --> EC
    KK --> KC
    DC --> EC
    DC --> KC

    EC --> BC1
    KC --> BC1

    MM --> WIN
    CB --> SDK
    KK --> WINK
    KL --> API

    WIN --> ETH
    WINK --> KLAY
    API --> KLAY
    SDK --> POLY

    style APP fill:#e1f5ff
    style WM fill:#fff3e0
    style WE fill:#fff3e0
    style WS fill:#fff3e0
    style MM fill:#f3e5f5
    style KK fill:#f3e5f5
    style KL fill:#f3e5f5
```

## Core Principles

### 1. **Singleton State Management**

All major components use the Singleton pattern to ensure **single source of truth**:

```
┌─────────────────────────────────────┐
│       WalletManager (Singleton)     │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Current State:               │ │
│  │  • walletType: METAMASK       │ │
│  │  • address: 0x123...          │ │
│  │  • chainId: 1                 │ │
│  │  • connector: MetamaskConn    │ │
│  └───────────────────────────────┘ │
│                                     │
│  Only ONE wallet can be active at  │
│  any time. Prevents:               │
│  • Conflicting connections         │
│  • State desynchronization         │
│  • Unexpected behavior             │
└─────────────────────────────────────┘
```

### 2. **Type Safety First**

Strong TypeScript typing throughout:

```typescript
// Events are type-safe
interface AddressChangeEvent extends IWalletConnectorEventBase {
  type: WalletConnectorEventType.WALLET_CHANGE_ADDRESS;
  payload: {
    address: string;
    previousAddress: string;
  };
}

// Wallets are enumerated
enum WalletType {
  METAMASK = 'METAMASK',
  KAIKAS = 'KAIKAS',
  // ...
}

// Return types are explicit
async sendTransaction(data: ITransactionData): Promise<ITransactionResult>
```

**Benefits**:
- Compile-time error checking
- IDE autocomplete
- Refactoring safety
- Self-documenting code

### 3. **Provider Abstraction**

The library handles two fundamentally different provider types:

```
┌───────────────────────────────────────────────────┐
│         Provider-Based Wallets                    │
│  (Browser injection, event-driven)                │
│                                                   │
│  window.ethereum / window.klaytn                  │
│  ├─ Methods: request(), send(), enable()          │
│  └─ Events: accountsChanged, chainChanged         │
│                                                   │
│  Examples: Metamask, Kaikas, Coinbase             │
└───────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────┐
│         Server-Based Wallets                      │
│  (REST API, polling-based)                        │
│                                                   │
│  HTTP API Endpoints                               │
│  ├─ Request: Generate QR/Deeplink                 │
│  ├─ Poll: Check status every N seconds            │
│  └─ Complete: Get result when done                │
│                                                   │
│  Examples: Klip                                   │
└───────────────────────────────────────────────────┘

         Both implement: IWalletConnector
              (Unified interface)
```

### 4. **Defensive Programming**

Multiple layers of error handling and validation:

```
┌──────────────────────────────────────────┐
│  1. Input Validation                     │
│     ├─ Check required parameters         │
│     ├─ Validate types                    │
│     └─ Sanitize inputs                   │
└──────────────┬───────────────────────────┘
               ▼
┌──────────────────────────────────────────┐
│  2. State Validation                     │
│     ├─ Check wallet is connected         │
│     ├─ Verify chain matches target       │
│     └─ Confirm wallet is unlocked        │
└──────────────┬───────────────────────────┘
               ▼
┌──────────────────────────────────────────┐
│  3. Provider Checks                      │
│     ├─ Ensure provider exists            │
│     ├─ Check provider methods            │
│     └─ Validate provider state           │
└──────────────┬───────────────────────────┘
               ▼
┌──────────────────────────────────────────┐
│  4. Error Handling                       │
│     ├─ Try-catch blocks                  │
│     ├─ Typed exceptions                  │
│     ├─ Error event emission              │
│     └─ Graceful degradation              │
└──────────────────────────────────────────┘
```

## Layer Architecture

The library uses a **5-layer architecture**:

```
┌─────────────────────────────────────────────────────────┐
│  Layer 1: Application Layer                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│  • Your DApp code                                       │
│  • React/Vue/Angular components                         │
│  • State management (Redux, MobX, etc.)                 │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 2: Facade/Manager Layer                          │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│  Components: WalletManager, WalletSelector,             │
│             WalletEventListener, Config                 │
│                                                         │
│  Purpose: Provide simple, high-level API                │
│  • Initialize library                                   │
│  • Connect/disconnect wallets                           │
│  • Listen to events                                     │
│  • Manage global state                                  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 3: Connector Abstraction Layer                   │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│  Components: IWalletConnector interface,                │
│             Base connector classes                      │
│                                                         │
│  Purpose: Define unified wallet interface               │
│  • Standard methods (activate, sign, etc.)              │
│  • Event callbacks                                      │
│  • State management helpers                             │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 4: Connector Implementation Layer                │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│  Components: MetamaskConnector, KaikasConnector, etc.   │
│                                                         │
│  Purpose: Wallet-specific logic                         │
│  • Provider detection                                   │
│  • API call translation                                 │
│  • Event handling                                       │
│  • Error handling                                       │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 5: Provider/Blockchain Layer                     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│  Components: window.ethereum, window.klaytn,            │
│             Coinbase SDK, REST APIs, Web3, Caver        │
│                                                         │
│  Purpose: Actual blockchain interaction                 │
│  • Wallet browser injection                             │
│  • RPC calls                                            │
│  • Transaction signing                                  │
│  • Event emission                                       │
└─────────────────────────────────────────────────────────┘
```

### Layer Responsibilities

| Layer | Can Call | Cannot Call | Why |
|-------|----------|-------------|-----|
| Application | Manager, Selector, Events | Connectors directly | Encapsulation |
| Manager | Selector, Events, Connectors | - | Orchestration layer |
| Abstraction | - | - | Interface only |
| Implementation | Provider, Web3, Caver | Application | Separation of concerns |
| Provider | Blockchain | Application | No upward dependencies |

## Module Organization

The codebase is organized into **9 functional modules**:

```
src/
├── 📁 config/           ← Global configuration singleton
│   └── config.ts        (baseUrl, appName, chainId, etc.)
│
├── 📁 connector/        ← Wallet connector implementations
│   ├── BaseImplementation/
│   │   ├── BaseChangeEventHandler.ts
│   │   ├── EthereumConnector.ts  (Web3-based)
│   │   └── KlaytnConnector.ts    (Caver-based)
│   │
│   ├── MetamaskConnector/
│   ├── KaikasConnector/
│   ├── KlipConnector/
│   ├── CoinbaseConnector/
│   ├── DcentConnector/
│   ├── KaikasMobileConnector/
│   └── WalletConnectConnector/
│
├── 📁 contract/         ← Contract ABI encoding
│   ├── interface/
│   ├── Web3ContractEncoder.ts
│   └── CaverContractEncoder.ts
│
├── 📁 enum/             ← Type enumerations
│   ├── ChainType.ts     (ETHEREUM, KLAYTN, etc.)
│   ├── SignType.ts      (PERSONAL_SIGN, etc.)
│   └── WalletType.ts    (METAMASK, KAIKAS, etc.)
│
├── 📁 event/            ← Event system
│   ├── event-listener.ts
│   ├── event-type.ts
│   └── event-payload.ts
│
├── 📁 exception/        ← Custom exceptions
│   ├── TransactionException.ts
│   └── CommonException.ts
│
├── 📁 interface/        ← TypeScript interfaces
│   ├── IWalletConnector.ts
│   ├── IQRConnector.ts
│   ├── ITransactionData.ts
│   └── ... (20+ interface files)
│
├── 📁 manager/          ← State management
│   └── wallet-manager.ts
│
├── 📁 selector/         ← Factory pattern
│   ├── wallet-selector.ts
│   └── walletmap.ts
│
└── 📁 util/             ← Utility functions
    ├── chain-util.ts
    ├── session-storage-helper.ts
    └── common-util.ts
```

### Module Dependencies

```mermaid
graph LR
    subgraph "Core Modules"
        ENUM[enum]
        INTF[interface]
        UTIL[util]
        CFG[config]
    end

    subgraph "Business Logic"
        CONN[connector]
        CNTR[contract]
        EVNT[event]
        EXCEP[exception]
    end

    subgraph "High-Level API"
        MGR[manager]
        SEL[selector]
    end

    CONN --> ENUM
    CONN --> INTF
    CONN --> UTIL
    CONN --> CFG
    CONN --> CNTR
    CONN --> EVNT
    CONN --> EXCEP

    MGR --> CONN
    MGR --> EVNT
    MGR --> SEL
    MGR --> UTIL

    SEL --> CONN
    SEL --> ENUM

    CNTR --> INTF
    EVNT --> ENUM
    EVNT --> INTF

    style ENUM fill:#e8f5e9
    style INTF fill:#e8f5e9
    style UTIL fill:#e8f5e9
    style CFG fill:#e8f5e9
    style MGR fill:#fff3e0
    style SEL fill:#fff3e0
```

### Import Rules

To maintain clean architecture, the following import rules are enforced:

```
┌─────────────────────────────────────────┐
│  High-Level (manager, selector)         │
│  CAN import: connector, event, util     │
│  CANNOT import: each other              │
└─────────────────────────────────────────┘
           ↓ depends on
┌─────────────────────────────────────────┐
│  Mid-Level (connector, contract, event) │
│  CAN import: interface, enum, util      │
│  CANNOT import: manager, selector       │
└─────────────────────────────────────────┘
           ↓ depends on
┌─────────────────────────────────────────┐
│  Low-Level (interface, enum, util)      │
│  CAN import: each other                 │
│  CANNOT import: anything above          │
└─────────────────────────────────────────┘
```

## Summary

The `@jhseong7/wallet-connector` library is a well-architected, production-ready solution for multi-chain wallet integration. Its design prioritizes:

✅ **Developer Experience**: Simple API, strong typing, comprehensive events
✅ **Extensibility**: Easy to add new wallets and chains
✅ **Reliability**: Defensive programming, error handling, state management
✅ **Maintainability**: Clean architecture, single responsibility, documentation
✅ **Performance**: Singleton pattern, efficient state management, tree-shakeable

The modular architecture and clear separation of concerns make it suitable for projects ranging from simple DApps to complex multi-chain applications.

---

**Next Steps**:
- [Component Guide](./02-component-guide.md) - Deep dive into each component
- [API Reference](./03-api-reference.md) - Detailed API documentation
- [Integration Guide](./04-integration-guide.md) - How to use the library
