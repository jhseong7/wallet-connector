# Design Patterns

## Table of Contents
- [Singleton Pattern](#singleton-pattern)
- [Factory Pattern](#factory-pattern)
- [Strategy Pattern](#strategy-pattern)
- [Observer Pattern](#observer-pattern)
- [Template Method Pattern](#template-method-pattern)
- [Adapter Pattern](#adapter-pattern)
- [Facade Pattern](#facade-pattern)
- [Interface Segregation](#interface-segregation)
- [State Machine Pattern](#state-machine-pattern)

---

## Singleton Pattern

### Overview

The Singleton pattern ensures a class has only one instance and provides a global point of access to it.

### Usage in Library

Almost all major components use Singleton:
- `WalletManager`
- `WalletEventListener`
- `Config`
- All connector classes (MetamaskConnector, KaikasConnector, etc.)

### Implementation

```typescript
class WalletManager {
  private static instance: WalletManager;

  // Private constructor prevents external instantiation
  private constructor() {
    // Initialization logic
  }

  // Single point of access
  public static getInstance(): WalletManager {
    if (!WalletManager.instance) {
      WalletManager.instance = new WalletManager();
    }
    return WalletManager.instance;
  }

  // Optional: Explicit initialization with options
  public static initialize(options: IWalletManagerOptions): WalletManager {
    if (!WalletManager.instance) {
      WalletManager.instance = new WalletManager();
    }
    WalletManager.instance.setOptions(options);
    return WalletManager.instance;
  }
}
```

### ASCII Diagram

```
┌─────────────────────────────────────────┐
│         WalletManager Class             │
├─────────────────────────────────────────┤
│  - static instance: WalletManager       │
│  - constructor() [PRIVATE]              │
│  + getInstance(): WalletManager         │
└─────────────────────────────────────────┘
              │
              │ Stores
              ▼
┌─────────────────────────────────────────┐
│    Single WalletManager Instance        │
│                                         │
│  All parts of the application           │
│  access the SAME instance               │
└─────────────────────────────────────────┘
```

### Benefits

✅ **Single Source of Truth**: One instance = one state
✅ **Global Access**: Easy to access from anywhere
✅ **Memory Efficiency**: No duplicate instances
✅ **Consistent State**: No synchronization issues

### Why Use It Here?

**For WalletManager**:
```
❌ Problem Without Singleton:
   App has 2 WalletManager instances
   Instance 1 connects Metamask
   Instance 2 doesn't know about it
   → State desynchronization

✅ Solution With Singleton:
   Only 1 WalletManager exists
   All components see the same state
   → Consistent wallet connection state
```

**For Connectors**:
```
❌ Problem Without Singleton:
   Component A creates MetamaskConnector
   Component B creates another MetamaskConnector
   → Two connections to same wallet
   → Duplicate event listeners
   → Memory waste

✅ Solution With Singleton:
   MetamaskConnector.create() always returns same instance
   → One connection per wallet type
   → Single event listener
   → Efficient resource usage
```

### Pattern Flow

```mermaid
sequenceDiagram
    participant App1 as Component 1
    participant App2 as Component 2
    participant WM as WalletManager

    App1->>WM: getInstance()
    Note over WM: Creates instance if needed
    WM-->>App1: Returns instance

    App2->>WM: getInstance()
    Note over WM: Instance already exists
    WM-->>App2: Returns SAME instance

    Note over App1,App2: Both components share same state
```

---

## Factory Pattern

### Overview

Factory pattern provides an interface for creating objects without specifying their exact class.

### Usage in Library

`WalletSelector` implements the Factory pattern to create wallet connectors.

### Implementation

```typescript
class WalletSelector {
  public static getByWalletType(type: WalletType): IWalletConnector {
    switch (type) {
      case WalletType.METAMASK:
        return MetamaskConnector.create();

      case WalletType.KAIKAS:
        return KaikasConnector.create();

      case WalletType.KLIP:
        return KlipConnector.create();

      case WalletType.COINBASE:
        return CoinbaseConnector.create();

      // ... other wallets

      default:
        throw new Error(`Unsupported wallet type: ${type}`);
    }
  }
}
```

### ASCII Diagram

```
                    WalletSelector
                   (Factory Class)
                          │
     ┌────────────────────┼────────────────────┐
     │                    │                    │
     ▼                    ▼                    ▼
getByWalletType()  getByChainType()     [Future methods]
     │
     │ Based on WalletType enum
     │
     ├─ METAMASK ──────► MetamaskConnector.create()
     ├─ KAIKAS ────────► KaikasConnector.create()
     ├─ KLIP ──────────► KlipConnector.create()
     └─ COINBASE ──────► CoinbaseConnector.create()
                              │
                              ▼
                    IWalletConnector
                    (Common Interface)
```

### Benefits

✅ **Decoupling**: Client doesn't need to know concrete classes
✅ **Encapsulation**: Object creation logic in one place
✅ **Extensibility**: Easy to add new wallet types
✅ **Type Safety**: Returns common interface

### Why Use It Here?

```typescript
// ❌ Without Factory - Client must know all implementations
import { MetamaskConnector } from './connector/MetamaskConnector';
import { KaikasConnector } from './connector/KaikasConnector';
// ... 10 more imports

function connectWallet(type: string) {
  if (type === 'METAMASK') {
    return new MetamaskConnector();
  } else if (type === 'KAIKAS') {
    return new KaikasConnector();
  }
  // ... repetitive code
}

// ✅ With Factory - Clean and simple
import { WalletSelector, WalletType } from '@jhseong7/wallet-connector';

function connectWallet(type: WalletType) {
  return WalletSelector.getByWalletType(type);
}
```

### Open-Closed Principle

The factory is **open for extension, closed for modification**:

```typescript
// Adding a new wallet:
// 1. Create new connector class
class NewWalletConnector implements IWalletConnector {
  // Implementation
}

// 2. Add enum value
enum WalletType {
  // ... existing
  NEW_WALLET = 'NEW_WALLET'
}

// 3. Update factory (only place to modify)
case WalletType.NEW_WALLET:
  return NewWalletConnector.create();
```

---

## Strategy Pattern

### Overview

Strategy pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable.

### Usage in Library

Different wallet connectors are strategies for wallet interaction.

### Implementation

```typescript
// Strategy Interface
interface IWalletConnector {
  activate(): Promise<void>;
  sign(message: string): Promise<string>;
  sendTransaction(data: ITransactionData): Promise<ITransactionResult>;
  // ... common methods
}

// Concrete Strategy 1: Metamask
class MetamaskConnector implements IWalletConnector {
  async activate() {
    // Metamask-specific activation
    const accounts = await window.ethereum.request({
      method: 'eth_requestAccounts'
    });
  }
}

// Concrete Strategy 2: Klip
class KlipConnector implements IWalletConnector {
  async activate() {
    // Klip-specific activation (QR code, REST API)
    const { request_key } = await this.requestPrepare();
    this.startPolling(request_key);
  }
}

// Context (uses strategies)
class WalletManager {
  private strategy: IWalletConnector;

  setWalletConnector(connector: IWalletConnector) {
    this.strategy = connector;
  }

  // Delegates to strategy
  async connect() {
    return this.strategy.activate();
  }
}
```

### ASCII Diagram

```
┌──────────────────────────────────────────────┐
│         IWalletConnector                     │
│         (Strategy Interface)                 │
│  + activate()                                │
│  + sign()                                    │
│  + sendTransaction()                         │
└──────────────┬───────────────────────────────┘
               │
    ┌──────────┴──────────┬──────────┬─────────┐
    ▼                     ▼          ▼         ▼
┌─────────┐         ┌─────────┐  ┌─────────┐  ...
│Metamask │         │ Kaikas  │  │  Klip   │
│Strategy │         │Strategy │  │Strategy │
└─────────┘         └─────────┘  └─────────┘
    │                     │          │
    ▼                     ▼          ▼
Browser              Browser      REST API
Extension            Extension    + Polling
```

### Benefits

✅ **Interchangeability**: Swap wallets without changing client code
✅ **Encapsulation**: Each strategy encapsulates its algorithm
✅ **Open-Closed**: Add new strategies without modifying context

### Example

```typescript
// Client code doesn't change when switching strategies
const manager = WalletManager.getInstance();

// Strategy 1: Metamask
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
manager.setWalletConnector(metamask);
await metamask.activate();

// Strategy 2: Klip (same interface, different implementation)
const klip = WalletSelector.getByWalletType(WalletType.KLIP);
manager.setWalletConnector(klip);
await klip.activate();  // Completely different under the hood!
```

### Strategy Comparison

```
┌──────────────┬─────────────────┬────────────────┬──────────────┐
│  Strategy    │  Provider Type  │  Interaction   │  Events      │
├──────────────┼─────────────────┼────────────────┼──────────────┤
│  Metamask    │  window.ethereum│  Direct call   │  Native      │
│  Kaikas      │  window.klaytn  │  Direct call   │  Native      │
│  Klip        │  REST API       │  Polling       │  Simulated   │
│  Coinbase    │  SDK Provider   │  SDK wrapper   │  SDK events  │
│  WalletConn  │  WC Provider    │  WC protocol   │  WC events   │
└──────────────┴─────────────────┴────────────────┴──────────────┘

All expose the SAME interface to the client!
```

---

## Observer Pattern

### Overview

Observer pattern defines one-to-many dependency where when one object changes state, all dependents are notified.

### Usage in Library

`WalletEventListener` implements Observer (Pub-Sub) pattern.

### Implementation

```typescript
// Subject (Publisher)
class WalletEventListener {
  private listeners: Map<string, IEventListener> = new Map();

  // Subscribe
  public static addEventListener(
    id: string,
    callback: (type: WalletConnectorEventType, payload: any) => void
  ): void {
    this.getInstance().listeners.set(id, { callback });
  }

  // Unsubscribe
  public static removeEventListener(id: string): void {
    this.getInstance().listeners.delete(id);
  }

  // Notify all
  public static dispatchEvent(event: IWalletConnectorEventBase): void {
    const instance = this.getInstance();

    instance.listeners.forEach((listener) => {
      // Check filter
      if (!listener.eventTypes || listener.eventTypes.includes(event.type)) {
        listener.callback(event.type, event.payload);
      }
    });
  }
}

// Observer (Subscriber)
WalletEventListener.addEventListener('my-component', (type, payload) => {
  console.log('Received event:', type, payload);
});
```

### ASCII Diagram

```
┌─────────────────────────────────────────────────┐
│       WalletEventListener                       │
│          (Subject/Publisher)                    │
│                                                 │
│  listeners: Map<string, IEventListener>         │
│  • addEventListener(id, callback)               │
│  • dispatchEvent(event)                         │
└──────────────┬──────────────────────────────────┘
               │
               │ dispatchEvent()
               │
     ┌─────────┴─────────┬──────────┬──────────┐
     ▼                   ▼          ▼          ▼
┌─────────┐        ┌─────────┐  ┌─────────┐  ...
│Observer1│        │Observer2│  │Observer3│
│         │        │         │  │         │
│UI Update│        │Analytics│  │  Store  │
└─────────┘        └─────────┘  └─────────┘
```

### Event Flow

```mermaid
sequenceDiagram
    participant Provider as Wallet Provider
    participant Connector as WalletConnector
    participant Subject as WalletEventListener
    participant Obs1 as Observer 1 (UI)
    participant Obs2 as Observer 2 (Analytics)

    Note over Obs1,Obs2: Registration Phase
    Obs1->>Subject: addEventListener('ui', callback1)
    Obs2->>Subject: addEventListener('analytics', callback2)

    Note over Provider,Subject: Event Occurs
    Provider->>Connector: accountsChanged event
    Connector->>Subject: dispatchEvent(WALLET_CHANGE_ADDRESS)

    Note over Subject: Notify all observers
    Subject->>Obs1: callback1(WALLET_CHANGE_ADDRESS, payload)
    Subject->>Obs2: callback2(WALLET_CHANGE_ADDRESS, payload)

    Note over Obs1: Updates UI
    Note over Obs2: Logs to analytics
```

### Benefits

✅ **Loose Coupling**: Observers don't know about each other
✅ **Dynamic Relationships**: Subscribe/unsubscribe at runtime
✅ **Broadcast Communication**: One event → many listeners
✅ **Extensibility**: Add observers without modifying subject

### Filtered Observers

The library supports filtered observers:

```typescript
// Global observer (receives ALL events)
WalletEventListener.addEventListener('global', (type, payload) => {
  // Called for every event
});

// Filtered observer (receives ONLY specified events)
WalletEventListener.addEventListenerForEvent(
  'filtered',
  [
    WalletConnectorEventType.WALLET_CONNECT,
    WalletConnectorEventType.WALLET_DISCONNECT
  ],
  (type, payload) => {
    // Called only for connect/disconnect events
  }
);
```

### Pattern Variation: Push vs Pull

```
┌──────────────────────────────────────────────┐
│  PUSH Model (Used in this library)          │
│                                              │
│  Subject pushes data to observers            │
│  • dispatchEvent(event)                      │
│  • Observers receive full payload            │
│  • No need to query subject                  │
│                                              │
│  ✅ Simple                                   │
│  ✅ Efficient (one send, many receive)       │
│  ❌ Observers get data they might not need   │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│  PULL Model (Alternative)                   │
│                                              │
│  Subject notifies change, observers pull     │
│  • notifyChange()                            │
│  • Observers call subject.getData()          │
│                                              │
│  ✅ Observers get only what they need        │
│  ❌ More complex                             │
│  ❌ Multiple queries to subject              │
└──────────────────────────────────────────────┘
```

---

## Template Method Pattern

### Overview

Template Method defines skeleton of algorithm, letting subclasses override specific steps.

### Usage in Library

Base connector classes define template methods that subclasses customize.

### Implementation

```typescript
// Abstract base class (Template)
abstract class EthereumConnector {
  // Template method (defines algorithm skeleton)
  async activate(): Promise<void> {
    // Step 1: Initialize provider (customizable)
    this.initProvider();

    // Step 2: Request accounts (common)
    const accounts = await this.provider.request({
      method: 'eth_requestAccounts'
    });

    // Step 3: Set state (common)
    this.currentAddress = accounts[0];

    // Step 4: Setup listeners (common)
    this.setupEventListeners();

    // Step 5: Post-activation hook (customizable)
    await this.onActivated();
  }

  // Abstract method (must be implemented by subclass)
  protected abstract initProvider(): void;

  // Hook method (can be overridden by subclass)
  protected async onActivated(): Promise<void> {
    // Default implementation: do nothing
  }

  // Common method (used by all subclasses)
  private setupEventListeners(): void {
    this.provider.on('accountsChanged', this.handleAccountsChanged);
    this.provider.on('chainChanged', this.handleChainChanged);
  }
}

// Concrete class
class MetamaskConnector extends EthereumConnector {
  // Implement required method
  protected initProvider(): void {
    if (!window.ethereum) {
      throw new Error('Metamask not found');
    }
    this.provider = window.ethereum;
    this.web3 = new Web3(this.provider);
  }

  // Optionally override hook
  protected async onActivated(): Promise<void> {
    // Metamask-specific post-activation logic
    console.log('Metamask activated');
  }
}

class CoinbaseConnector extends EthereumConnector {
  protected initProvider(): void {
    // Different initialization for Coinbase
    this.provider = new CoinbaseWalletProvider({
      appName: Config.getInstance().appName
    });
    this.web3 = new Web3(this.provider);
  }
}
```

### ASCII Diagram

```
┌─────────────────────────────────────────────┐
│       EthereumConnector (Abstract)          │
│         (Template Class)                    │
├─────────────────────────────────────────────┤
│  + activate() [TEMPLATE METHOD]             │
│      1. initProvider() ← ABSTRACT           │
│      2. requestAccounts() ← CONCRETE        │
│      3. setState() ← CONCRETE               │
│      4. setupListeners() ← CONCRETE         │
│      5. onActivated() ← HOOK                │
│                                             │
│  # initProvider() [ABSTRACT]                │
│  # onActivated() [HOOK]                     │
│  - setupEventListeners() [CONCRETE]         │
└──────────────┬──────────────────────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
┌──────────────┐  ┌──────────────┐
│  Metamask    │  │  Coinbase    │
│  Connector   │  │  Connector   │
├──────────────┤  ├──────────────┤
│ initProvider │  │ initProvider │
│  (window.    │  │  (Coinbase   │
│  ethereum)   │  │   SDK)       │
└──────────────┘  └──────────────┘
```

### Benefits

✅ **Code Reuse**: Common logic in base class
✅ **Consistency**: Same algorithm structure for all subclasses
✅ **Customization**: Subclasses override specific steps
✅ **Control**: Base class controls algorithm flow

### Template vs Strategy

```
┌────────────────────────────────────────────────┐
│  Template Method Pattern                       │
│  • Inheritance-based                           │
│  • Compile-time selection                      │
│  • Code reuse in base class                    │
│  • "is-a" relationship                         │
│                                                │
│  Use when: Subclasses share algorithm          │
│           structure but differ in steps        │
└────────────────────────────────────────────────┘

┌────────────────────────────────────────────────┐
│  Strategy Pattern                              │
│  • Composition-based                           │
│  • Runtime selection                           │
│  • Complete algorithm encapsulation            │
│  • "has-a" relationship                        │
│                                                │
│  Use when: Algorithms are completely           │
│           different and interchangeable        │
└────────────────────────────────────────────────┘

This library uses BOTH:
• Template Method: For base connector classes
• Strategy: For wallet connector selection
```

---

## Adapter Pattern

### Overview

Adapter pattern converts interface of a class into another interface clients expect.

### Usage in Library

`Web3ContractEncoder` and `CaverContractEncoder` adapt different libraries to common interface.

### Implementation

```typescript
// Target interface (what client expects)
interface IContractEncoder {
  encodeContract(abi: IABIItem[], address: string): IContract;
}

interface IContract {
  methods: {
    [functionName: string]: (...args: any[]) => IContractMethod;
  };
}

// Adaptee 1: Web3 (existing interface)
class Web3 {
  eth: {
    Contract: new (abi: any[], address: string) => Web3Contract;
  };
}

// Adapter 1: Adapts Web3 to IContractEncoder
class Web3ContractEncoder implements IContractEncoder {
  constructor(private web3: Web3) {}

  encodeContract(abi: IABIItem[], address: string): IContract {
    // Convert IABIItem[] to Web3 ABI format
    const web3Abi = this.convertToWeb3ABI(abi);

    // Create Web3 contract
    const web3Contract = new this.web3.eth.Contract(web3Abi, address);

    // Wrap in IContract interface
    return this.wrapContract(web3Contract);
  }

  private convertToWeb3ABI(abi: IABIItem[]): any[] {
    // Conversion logic
  }

  private wrapContract(web3Contract: any): IContract {
    // Wrapping logic
  }
}

// Adaptee 2: Caver (different existing interface)
class Caver {
  contract: new (abi: any[], address: string) => CaverContract;
}

// Adapter 2: Adapts Caver to IContractEncoder
class CaverContractEncoder implements IContractEncoder {
  constructor(private caver: Caver) {}

  encodeContract(abi: IABIItem[], address: string): IContract {
    // Convert IABIItem[] to Caver ABI format
    const caverAbi = this.convertToCaverABI(abi);

    // Create Caver contract
    const caverContract = new this.caver.contract(caverAbi, address);

    // Wrap in IContract interface
    return this.wrapContract(caverContract);
  }

  private convertToCaverABI(abi: IABIItem[]): any[] {
    // Different conversion logic
  }

  private wrapContract(caverContract: any): IContract {
    // Wrapping logic
  }
}

// Client code (doesn't know about Web3 or Caver)
class EthereumConnector {
  encodeContract(abi: IABIItem[], address: string): IContract {
    const encoder = new Web3ContractEncoder(this.web3);
    return encoder.encodeContract(abi, address);
  }
}
```

### ASCII Diagram

```
┌──────────────────────────────────────────┐
│  Client (WalletConnector)                │
│                                          │
│  Expects: IContractEncoder interface     │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│  IContractEncoder (Target Interface)     │
│  + encodeContract(abi, address)          │
└──────┬────────────────────┬──────────────┘
       │                    │
       ▼                    ▼
┌─────────────────┐  ┌─────────────────┐
│ Web3Contract    │  │ CaverContract   │
│ Encoder         │  │ Encoder         │
│ (Adapter)       │  │ (Adapter)       │
└────────┬────────┘  └────────┬────────┘
         │                    │
         ▼                    ▼
┌─────────────────┐  ┌─────────────────┐
│  Web3           │  │  Caver          │
│  (Adaptee)      │  │  (Adaptee)      │
│                 │  │                 │
│ Different API   │  │ Different API   │
└─────────────────┘  └─────────────────┘
```

### Benefits

✅ **Compatibility**: Reuse existing classes with incompatible interfaces
✅ **Decoupling**: Client independent of specific libraries
✅ **Flexibility**: Easy to switch libraries

### Real Example

```typescript
// Without Adapter (client must handle both libraries)
class BadConnector {
  sendTransaction(data: ITransactionData) {
    if (this.isWeb3) {
      // Web3-specific ABI format
      const web3Abi = convertToWeb3Format(data.abi);
      const contract = new this.web3.eth.Contract(web3Abi, data.to);
      return contract.methods[data.functionName](...data.params).send();
    } else {
      // Caver-specific ABI format
      const caverAbi = convertToCaverFormat(data.abi);
      const contract = new this.caver.contract(caverAbi, data.to);
      return contract.methods[data.functionName](...data.params).send();
    }
  }
}

// With Adapter (client uses unified interface)
class GoodConnector {
  sendTransaction(data: ITransactionData) {
    // Same code for both Web3 and Caver!
    const contract = this.encodeContract(data.abi, data.to);
    return contract.methods[data.functionName](...data.params).send();
  }
}
```

---

## Facade Pattern

### Overview

Facade provides simplified interface to complex subsystem.

### Usage in Library

`WalletManager` acts as a Facade to the complex wallet connector system.

### Implementation

```typescript
// Complex Subsystem
// ├─ WalletSelector (Factory)
// ├─ WalletEventListener (Event Bus)
// ├─ SessionStorageHelper (Persistence)
// ├─ Individual Connectors (10+ classes)
// └─ Config (Configuration)

// Facade: Simplifies interaction with subsystem
class WalletManager {
  // Simple methods hide complexity

  // Instead of:
  // 1. WalletSelector.getByWalletType()
  // 2. connector.activate()
  // 3. this.setWalletConnector()
  // 4. SessionStorageHelper.saveState()
  // 5. WalletEventListener.dispatchEvent()

  // Client just calls:
  async connectWallet(walletType: WalletType) {
    const connector = WalletSelector.getByWalletType(walletType);
    await connector.activate();
    this.setWalletConnector(connector);
    // Facade handles all the rest internally
  }

  // Hides auto-reconnect complexity
  private async restoreWalletState() {
    const state = SessionStorageHelper.getItem('wallet-state');
    if (!state) return;

    const connector = WalletSelector.getByWalletType(state.walletType);
    const restored = await connector.restoreState(state.address, state.chainId);

    if (restored) {
      this.setWalletConnector(connector);
      WalletEventListener.dispatchEvent({
        type: WalletConnectorEventType.WALLET_AUTO_CONNECTED,
        payload: { /* ... */ }
      });
    }
  }
}
```

### ASCII Diagram

```
┌────────────────────────────────────────────┐
│  Client Application                        │
└──────────────┬─────────────────────────────┘
               │ Simple interface
               ▼
┌────────────────────────────────────────────┐
│        WalletManager (Facade)              │
│                                            │
│  + connectWallet(type)                     │
│  + disconnectWallet()                      │
│  + registerOnAddressChange(callback)       │
│                                            │
│  Provides simple, high-level API           │
└──────┬─────────────────────────────────────┘
       │ Coordinates complex subsystem
       │
       ├─────────┬─────────┬──────────┬───────┐
       ▼         ▼         ▼          ▼       ▼
┌──────────┐┌─────────┐┌────────┐┌────────┐┌────┐
│ Wallet   ││ Event   ││Session ││Config  ││...│
│ Selector ││Listener ││Storage ││        ││   │
└──────────┘└─────────┘└────────┘└────────┘└────┘
      │
      └─► Connectors (10+ classes)
```

### Benefits

✅ **Simplicity**: Simple interface to complex system
✅ **Decoupling**: Clients don't depend on subsystem details
✅ **Convenience**: Common tasks in single method
✅ **Flexibility**: Can still access subsystem directly if needed

---

## Interface Segregation

### Overview

Clients should not depend on interfaces they don't use. Many client-specific interfaces are better than one general-purpose interface.

### Usage in Library

Wallet capabilities are split into multiple interfaces:
- `IWalletConnector` (base)
- `IQRConnector` (QR code capability)
- `IDeepLinkConnector` (deep link capability)
- `IExtensionConnector` (browser extension capability)

### Implementation

```typescript
// Base interface (all wallets must implement)
interface IWalletConnector {
  activate(): Promise<void>;
  sign(message: string): Promise<string>;
  sendTransaction(data: ITransactionData): Promise<ITransactionResult>;
  // ... core methods
}

// Segregated interface: QR code capability
interface IQRConnector {
  qrCode: string;
  setQrCodeSetCallback(callback: (qr: string, deeplink: string) => void): void;
  abortPendingActivation(): void;
}

// Segregated interface: Deep link capability
interface IDeepLinkConnector {
  deeplink: string;
  setDeeplinkSetCallback(callback: (deeplink: string) => void): void;
  abortPendingActivation(): void;
}

// Segregated interface: Extension capability
interface IExtensionConnector {
  hasExtension(): boolean;
  getInstallLink(): string;
}

// Wallets implement only what they support

// Metamask: Extension only
class MetamaskConnector implements
  IWalletConnector,
  IExtensionConnector {
  // ✅ Has extension methods
  // ❌ No QR code methods (doesn't need them)
}

// Klip: QR and Deep Link
class KlipConnector implements
  IWalletConnector,
  IQRConnector,
  IDeepLinkConnector {
  // ✅ Has QR and deep link methods
  // ❌ No extension methods (doesn't need them)
}
```

### ASCII Diagram

```
      IWalletConnector
      (Base Interface)
      activate()
      sign()
      sendTransaction()
             │
    ┌────────┼────────┬─────────┐
    │        │        │         │
    ▼        ▼        ▼         ▼
IQRConn  IDeepLink  IExtension  [Future]
qrCode   deeplink   hasExt()    capabilities
setQR()  setDeep()  getLink()
abort()  abort()

Composition:

┌─────────────────────────────────┐
│ MetamaskConnector               │
│ implements:                     │
│   ✓ IWalletConnector            │
│   ✓ IExtensionConnector         │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│ KlipConnector                   │
│ implements:                     │
│   ✓ IWalletConnector            │
│   ✓ IQRConnector                │
│   ✓ IDeepLinkConnector          │
└─────────────────────────────────┘
```

### Benefits

✅ **Focused Interfaces**: Each interface has single purpose
✅ **Flexibility**: Compose interfaces as needed
✅ **Type Safety**: Compile-time guarantee of capabilities
✅ **Maintainability**: Changes don't affect unrelated clients

### Type-Safe Capability Checking

```typescript
// Check if connector supports QR codes
function supportsQR(connector: IWalletConnector): connector is IQRConnector {
  return 'qrCode' in connector;
}

// Usage
const connector = WalletSelector.getByWalletType(walletType);

if (supportsQR(connector)) {
  // TypeScript knows connector has QR methods
  connector.setQrCodeSetCallback((qr) => {
    displayQRCode(qr);
  });
}
```

---

## State Machine Pattern

### Overview

State Machine models behavior as transitions between states.

### Usage in Library

`WalletManager` implements a state machine for connection lifecycle.

### States

```typescript
enum ConnectionState {
  DISCONNECTED,    // No wallet connected
  CONNECTING,      // Connection in progress
  CONNECTED,       // Wallet connected
  DISCONNECTING,   // Disconnection in progress
  ERROR           // Error state
}
```

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Disconnected

    Disconnected --> Connecting: setWalletConnector()
    Connecting --> Connected: activate() success
    Connecting --> Error: activate() failure
    Connecting --> Disconnected: User cancels

    Connected --> Connected: Address/Chain change
    Connected --> Disconnecting: disconnectWallet()
    Connected --> Error: Chain mismatch detected

    Disconnecting --> Disconnected: Cleanup complete

    Error --> Disconnected: Clear error

    Disconnected --> [*]
```

### Implementation

```typescript
class WalletManager {
  private _state: ConnectionState = ConnectionState.DISCONNECTED;
  private _connector: IWalletConnector | null = null;

  // State transition: DISCONNECTED → CONNECTING → CONNECTED
  async setWalletConnector(connector: IWalletConnector) {
    // Validate transition
    if (this._state === ConnectionState.CONNECTING) {
      throw new Error('Connection already in progress');
    }

    try {
      // Transition to CONNECTING
      this._state = ConnectionState.CONNECTING;

      // Perform connection
      this._connector = connector;
      this.setupCallbacks(connector);

      // Transition to CONNECTED
      this._state = ConnectionState.CONNECTED;

      // Emit event
      WalletEventListener.dispatchEvent({
        type: WalletConnectorEventType.WALLET_CONNECT,
        payload: { /* ... */ }
      });
    } catch (error) {
      // Transition to ERROR
      this._state = ConnectionState.ERROR;
      throw error;
    }
  }

  // State transition: CONNECTED → DISCONNECTING → DISCONNECTED
  disconnectWallet() {
    if (this._state !== ConnectionState.CONNECTED) {
      return;  // Invalid transition
    }

    // Transition to DISCONNECTING
    this._state = ConnectionState.DISCONNECTING;

    // Cleanup
    this._connector = null;
    SessionStorageHelper.removeItem('wallet-state');

    // Transition to DISCONNECTED
    this._state = ConnectionState.DISCONNECTED;

    // Emit event
    WalletEventListener.dispatchEvent({
      type: WalletConnectorEventType.WALLET_DISCONNECT,
      payload: {}
    });
  }

  // Auto-disconnect on chain mismatch
  private checkTargetChain() {
    if (this._state !== ConnectionState.CONNECTED) {
      return;
    }

    const currentChain = Number(this._connector?.chainId);
    if (currentChain !== this._options.targetChainId) {
      // Transition: CONNECTED → ERROR → DISCONNECTED
      this._state = ConnectionState.ERROR;
      this.disconnectWallet();

      WalletEventListener.dispatchEvent({
        type: WalletConnectorEventType.ERROR_WRONG_NETWORK,
        payload: { /* ... */ }
      });
    }
  }
}
```

### Benefits

✅ **Clear States**: Explicit states and transitions
✅ **Validation**: Prevent invalid state transitions
✅ **Debugging**: Easy to track state history
✅ **Predictability**: Deterministic behavior

---

## Pattern Summary

| Pattern | Usage | Benefit |
|---------|-------|---------|
| **Singleton** | WalletManager, Connectors, Config | Single source of truth |
| **Factory** | WalletSelector | Encapsulate object creation |
| **Strategy** | Different wallet connectors | Interchangeable algorithms |
| **Observer** | WalletEventListener | Event-driven communication |
| **Template Method** | Base connector classes | Code reuse with customization |
| **Adapter** | Contract encoders | Interface compatibility |
| **Facade** | WalletManager | Simplified API |
| **Interface Segregation** | Connector capabilities | Focused interfaces |
| **State Machine** | Connection lifecycle | State management |

### Pattern Interactions

```mermaid
graph TD
    Singleton[Singleton Pattern] --> Factory[Factory Pattern]
    Factory --> Strategy[Strategy Pattern]
    Strategy --> Adapter[Adapter Pattern]
    Strategy --> Template[Template Method]
    Singleton --> Facade[Facade Pattern]
    Facade --> Observer[Observer Pattern]
    Observer --> State[State Machine]

    style Singleton fill:#f9f
    style Factory fill:#ff9
    style Strategy fill:#9f9
    style Observer fill:#9ff
```

---

**Next**: [Flow Diagrams](./06-flow-diagrams.md)
