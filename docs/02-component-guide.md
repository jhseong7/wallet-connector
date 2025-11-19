# Component Guide

## Table of Contents
- [WalletManager](#walletmanager)
- [WalletSelector](#walletselector)
- [WalletEventListener](#walleteventlistener)
- [Connectors](#connectors)
- [Contract Encoders](#contract-encoders)
- [Configuration](#configuration)
- [Utility Modules](#utility-modules)

---

## WalletManager

**Location**: `src/manager/wallet-manager.ts`

**Purpose**: Central state machine that manages wallet connections, enforces single-wallet policy, and coordinates state changes.

### Architecture

```
╔═══════════════════════════════════════════════════════════╗
║                    WalletManager                          ║
║                   (Singleton Pattern)                     ║
╠═══════════════════════════════════════════════════════════╣
║  State:                                                   ║
║  • _walletConnector: IWalletConnector | null              ║
║  • _walletType: WalletType | null                         ║
║  • _chainType: ChainType | null                           ║
║  • _targetChainId: number | undefined                     ║
║  • _options: IWalletManagerOptions                        ║
╠═══════════════════════════════════════════════════════════╣
║  Core Methods:                                            ║
║  ├─ setWalletConnector(connector)                         ║
║  ├─ setWalletType(type)                                   ║
║  ├─ setChainType(chain)                                   ║
║  ├─ disconnectWallet()                                    ║
║  ├─ restoreWalletState()                                  ║
║  └─ checkTargetChain()                                    ║
╠═══════════════════════════════════════════════════════════╣
║  Event Handlers:                                          ║
║  ├─ registerOnAddressChange(key, callback)                ║
║  ├─ registerOnNetworkChange(key, callback)                ║
║  ├─ registerOnWalletChange(key, callback)                 ║
║  └─ unregister(key)                                       ║
╚═══════════════════════════════════════════════════════════╝
```

### Key Features

#### 1. **Single Wallet Enforcement**

Only one wallet can be connected at a time:

```typescript
setWalletConnector(connector: IWalletConnector) {
  // Disconnect previous wallet first
  if (this._walletConnector) {
    this.disconnectWallet();
  }

  // Set new connector
  this._walletConnector = connector;

  // Register callbacks for state changes
  connector.setOnAddressChangeCallback(this.onWalletAddressChange);
  connector.setOnNetworkChangeCallback(this.onWalletChainChange);

  // Save to session storage for auto-reconnect
  this.saveWalletState();
}
```

**State Machine**:
```
┌─────────────┐
│ DISCONNECTED│
└──────┬──────┘
       │ setWalletConnector()
       ▼
┌─────────────┐
│  CONNECTED  │◄─┐
│             │  │ Address/Chain Change
│  Wallet: X  │  │ (state update)
│  Address: Y │──┘
│  Chain: Z   │
└──────┬──────┘
       │ disconnectWallet()
       ▼
┌─────────────┐
│ DISCONNECTED│
└─────────────┘
```

#### 2. **Auto-Reconnect System**

Automatically restores wallet connection on page reload:

```mermaid
sequenceDiagram
    participant Page
    participant WalletManager
    participant SessionStorage
    participant Connector

    Page->>WalletManager: new WalletManager()
    activate WalletManager

    alt walletAutoConnect = true
        WalletManager->>SessionStorage: getWalletState()
        SessionStorage-->>WalletManager: { walletType, address, chainId }

        alt state exists && not expired
            WalletManager->>Connector: restoreState(address, chainId)

            alt restore successful
                Connector-->>WalletManager: ✓ Restored
                WalletManager->>WalletManager: setWalletConnector()
                WalletManager->>Page: Emit WALLET_AUTO_CONNECTED
            else restore failed
                WalletManager->>SessionStorage: clearWalletState()
                WalletManager->>Page: Emit ERROR_UNLOCK_REQUIRED
            end
        end
    end

    deactivate WalletManager
```

**Session Storage Structure**:
```typescript
interface IWalletState {
  address: string;
  chainId: number;
  chainType: ChainType;
  walletType: WalletType;
}

// Stored with expiry (default: 6 hours)
{
  data: IWalletState,
  expiry: 1700000000000  // Unix timestamp
}
```

#### 3. **Chain Mismatch Detection**

Automatically disconnects if wallet switches to wrong chain:

```
┌───────────────────────────────────────────────┐
│  WalletManager Configuration                  │
│  targetChainId: 1 (Ethereum Mainnet)          │
│  autoDisconnectOnChainMismatch: true          │
└───────────────┬───────────────────────────────┘
                │
                ▼
   ┌─────────────────────────────┐
   │  User switches chain in     │
   │  Metamask: 1 → 5 (Goerli)   │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │  Connector emits            │
   │  chainChanged event         │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │  WalletManager receives     │
   │  onWalletChainChange()      │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │  checkTargetChain()         │
   │  chainId (5) != target (1)  │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │  Auto-disconnect wallet     │
   │  Emit ERROR_WRONG_NETWORK   │
   └─────────────────────────────┘
```

#### 4. **MobX Integration**

Optional reactive state management:

```typescript
// Without MobX
const manager = WalletManager.initialize({
  useAsMobxStore: false  // Default
});

// With MobX
const manager = WalletManager.initialize({
  useAsMobxStore: true
});
// Now all state changes automatically trigger MobX reactions
```

**How it works**:
```typescript
constructor() {
  // ... initialization ...

  if (this._options.useAsMobxStore) {
    makeAutoObservable(this);  // Make all properties observable
  }
}
```

### Usage Examples

#### Basic Setup
```typescript
import { WalletManager } from '@jhseong7/wallet-connector';

const manager = WalletManager.initialize({
  targetChainId: 1,                        // Ethereum Mainnet
  walletAutoConnect: true,                 // Auto-restore on reload
  autoDisconnectOnChainMismatch: true,     // Disconnect on wrong chain
  useAsMobxStore: false
});
```

#### Connecting a Wallet
```typescript
import { WalletSelector, WalletType } from '@jhseong7/wallet-connector';

// Get connector instance
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);

// Activate wallet
await metamask.activate();

// Register with manager
WalletManager.getInstance().setWalletConnector(metamask);
```

#### Listening to State Changes
```typescript
const manager = WalletManager.getInstance();

// Address changes
manager.registerOnAddressChange('my-app', (newAddress, prevAddress) => {
  console.log(`Address changed: ${prevAddress} → ${newAddress}`);
});

// Network changes
manager.registerOnNetworkChange('my-app', (newChain, prevChain) => {
  console.log(`Chain changed: ${prevChain} → ${newChain}`);
});

// Wallet changes (any state change)
manager.registerOnWalletChange('my-app', () => {
  console.log('Wallet state changed');
  console.log('Current address:', manager.walletConnector?.currentAddress);
  console.log('Current chain:', manager.walletConnector?.chainId);
});

// Cleanup
manager.unregister('my-app');
```

### State Flow

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Initialized: initialize(options)

    Initialized --> CheckingAutoReconnect: constructor()
    CheckingAutoReconnect --> Disconnected: No saved state
    CheckingAutoReconnect --> Attempting: Has saved state

    Attempting --> Connected: Restore successful
    Attempting --> Disconnected: Restore failed

    Disconnected --> Connected: setWalletConnector()
    Connected --> Connected: Address/Chain change
    Connected --> Disconnected: disconnectWallet()
    Connected --> Disconnected: Chain mismatch detected

    Connected --> [*]: Application closes
    Disconnected --> [*]: Application closes
```

---

## WalletSelector

**Location**: `src/selector/wallet-selector.ts`

**Purpose**: Factory pattern implementation for creating wallet connector instances. Maps wallet types to their implementations.

### Architecture

```
╔════════════════════════════════════════════════════╗
║              WalletSelector                        ║
║             (Factory Pattern)                      ║
╠════════════════════════════════════════════════════╣
║  Methods:                                          ║
║  ├─ getByWalletType(type): IWalletConnector        ║
║  └─ getByChainType(chain): WalletType[]            ║
╠════════════════════════════════════════════════════╣
║  Mapping:                                          ║
║  WalletType → Connector Class                      ║
║  ChainType → Compatible WalletTypes[]              ║
╚════════════════════════════════════════════════════╝
```

### Wallet Mapping

The `walletmap.ts` file defines all wallet-chain relationships:

```typescript
// Ethereum wallets
export const ethereumWalletList: WalletType[] = [
  WalletType.METAMASK,
  WalletType.COINBASE,
  WalletType.DCENT_ETHEREUM,
  WalletType.WALLET_CONNECT
];

// Klaytn wallets
export const klaytnWalletList: WalletType[] = [
  WalletType.KAIKAS,
  WalletType.KAIKAS_MOBILE,
  WalletType.KLIP,
  WalletType.DCENT_KLAYTN
];

// Polygon wallets (same as Ethereum)
export const polygonWalletList: WalletType[] = ethereumWalletList;
```

### Selection Flow

```mermaid
graph TD
    Start[Application] --> Choice{Selection Method}

    Choice -->|By WalletType| GetByType[getByWalletType]
    Choice -->|By ChainType| GetByChain[getByChainType]

    GetByType --> Switch{Switch on Type}
    Switch -->|METAMASK| MM[MetamaskConnector.create]
    Switch -->|KAIKAS| KK[KaikasConnector.create]
    Switch -->|KLIP| KL[KlipConnector.create]
    Switch -->|COINBASE| CB[CoinbaseConnector.create]
    Switch -->|...| Other[Other connectors]

    MM --> Return1[Return connector instance]
    KK --> Return1
    KL --> Return1
    CB --> Return1
    Other --> Return1

    GetByChain --> ChainSwitch{Switch on Chain}
    ChainSwitch -->|ETHEREUM| EthList[ethereumWalletList]
    ChainSwitch -->|KLAYTN| KlayList[klaytnWalletList]
    ChainSwitch -->|POLYGON| PolyList[polygonWalletList]

    EthList --> Return2[Return WalletType array]
    KlayList --> Return2
    PolyList --> Return2

    style MM fill:#f9f
    style KK fill:#f9f
    style KL fill:#f9f
    style CB fill:#f9f
```

### Usage Examples

#### Get Connector by Wallet Type
```typescript
import { WalletSelector, WalletType } from '@jhseong7/wallet-connector';

// Get specific wallet connector
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
const kaikas = WalletSelector.getByWalletType(WalletType.KAIKAS);
const klip = WalletSelector.getByWalletType(WalletType.KLIP);

// Activate
await metamask.activate();
```

#### Get Compatible Wallets by Chain
```typescript
import { WalletSelector, ChainType } from '@jhseong7/wallet-connector';

// Get all wallets compatible with Ethereum
const ethereumWallets = WalletSelector.getByChainType(ChainType.ETHEREUM);
// Returns: [METAMASK, COINBASE, DCENT_ETHEREUM, WALLET_CONNECT]

// Get all wallets compatible with Klaytn
const klaytnWallets = WalletSelector.getByChainType(ChainType.KLAYTN);
// Returns: [KAIKAS, KAIKAS_MOBILE, KLIP, DCENT_KLAYTN]

// Render wallet selection UI
ethereumWallets.forEach(walletType => {
  const connector = WalletSelector.getByWalletType(walletType);
  // Display wallet option in UI
});
```

### Connector Creation Pattern

Each connector has a static `create()` factory method:

```typescript
class MetamaskConnector {
  private static instance: MetamaskConnector;

  public static create(): MetamaskConnector {
    if (!MetamaskConnector.instance) {
      MetamaskConnector.instance = new MetamaskConnector();
    }
    return MetamaskConnector.instance;
  }

  private constructor() {
    // Singleton - private constructor
  }
}
```

**Why this pattern?**
```
┌──────────────────────────────────────────┐
│  Singleton per Connector Type            │
│                                          │
│  Each wallet has exactly ONE instance    │
│  throughout the application lifetime     │
│                                          │
│  Benefits:                               │
│  ✓ Consistent state                      │
│  ✓ Memory efficiency                     │
│  ✓ Single provider connection            │
│  ✓ Simplified event handling             │
└──────────────────────────────────────────┘
```

---

## WalletEventListener

**Location**: `src/event/event-listener.ts`

**Purpose**: Centralized event bus using publisher-subscriber pattern. All wallet events flow through this singleton.

### Architecture

```
╔═══════════════════════════════════════════════════════╗
║            WalletEventListener                        ║
║           (Publisher-Subscriber Pattern)              ║
╠═══════════════════════════════════════════════════════╣
║  Event Registry:                                      ║
║  Map<string, IEventListener>                          ║
║    ├─ id: unique identifier                           ║
║    ├─ callback: (type, payload) => void               ║
║    └─ eventTypes?: WalletConnectorEventType[]         ║
╠═══════════════════════════════════════════════════════╣
║  Methods:                                             ║
║  ├─ addEventListener(id, callback)                    ║
║  ├─ addEventListenerForEvent(id, types, callback)     ║
║  ├─ removeEventListener(id)                           ║
║  └─ dispatchEvent(event)                              ║
╚═══════════════════════════════════════════════════════╝
```

### Event Types

The library defines **14 event types**:

```typescript
enum WalletConnectorEventType {
  // Connection Events
  WALLET_CONNECT = 'WALLET_CONNECT',
  WALLET_DISCONNECT = 'WALLET_DISCONNECT',
  WALLET_AUTO_CONNECTED = 'WALLET_AUTO_CONNECTED',

  // State Change Events
  WALLET_CHANGE_ADDRESS = 'WALLET_CHANGE_ADDRESS',
  WALLET_CHANGE_CHAIN = 'WALLET_CHANGE_CHAIN',
  WALLET_CHANGE = 'WALLET_CHANGE',

  // Error Events
  ERROR_WRONG_NETWORK = 'ERROR_WRONG_NETWORK',
  ERROR_UNLOCK_REQUIRED = 'ERROR_UNLOCK_REQUIRED',
  ERROR_USER_DENIED = 'ERROR_USER_DENIED',
  ERROR_TRANSACTION_FAILED = 'ERROR_TRANSACTION_FAILED',
  ERROR_SIGN_FAILED = 'ERROR_SIGN_FAILED',
  ERROR_PROVIDER_NOT_FOUND = 'ERROR_PROVIDER_NOT_FOUND',
  ERROR_UNKNOWN = 'ERROR_UNKNOWN',
  ERROR_UNSUPPORTED_CHAIN = 'ERROR_UNSUPPORTED_CHAIN'
}
```

### Event Flow

```mermaid
sequenceDiagram
    participant Provider as Wallet Provider
    participant Connector as WalletConnector
    participant Manager as WalletManager
    participant EventBus as WalletEventListener
    participant App as Application

    Note over App,EventBus: Registration Phase
    App->>EventBus: addEventListener('app-id', callback)

    Note over Provider,EventBus: Event Trigger
    Provider->>Connector: accountsChanged event
    Connector->>Manager: onWalletAddressChange()
    Manager->>Manager: Update internal state
    Manager->>EventBus: dispatchEvent(WALLET_CHANGE_ADDRESS)

    EventBus->>EventBus: Find all listeners
    loop For each listener
        EventBus->>App: callback(type, payload)
    end

    Note over App,EventBus: Cleanup Phase
    App->>EventBus: removeEventListener('app-id')
```

### Event Payloads

Each event has a typed payload:

```typescript
// Address change event
interface AddressChangeEvent extends IWalletConnectorEventBase {
  type: WalletConnectorEventType.WALLET_CHANGE_ADDRESS;
  payload: {
    address: string;
    previousAddress: string;
  };
}

// Chain change event
interface ChainChangeEvent extends IWalletConnectorEventBase {
  type: WalletConnectorEventType.WALLET_CHANGE_CHAIN;
  payload: {
    chainId: number;
    previousChainId: number;
  };
}

// Error event
interface ErrorEvent extends IWalletConnectorEventBase {
  type: WalletConnectorEventType.ERROR_*;
  payload: {
    error: Error;
    message: string;
  };
}
```

### Listener Types

```
┌────────────────────────────────────────────────┐
│  Global Listener                               │
│  Receives ALL events                           │
│                                                │
│  addEventListener(id, callback)                │
│                                                │
│  callback: (type, payload) => {                │
│    switch(type) {                              │
│      case WALLET_CONNECT: ...                  │
│      case WALLET_DISCONNECT: ...               │
│      case WALLET_CHANGE_ADDRESS: ...           │
│    }                                           │
│  }                                             │
└────────────────────────────────────────────────┘

┌────────────────────────────────────────────────┐
│  Filtered Listener                             │
│  Receives ONLY specified events                │
│                                                │
│  addEventListenerForEvent(id, [types], cb)     │
│                                                │
│  types: [                                      │
│    WALLET_CONNECT,                             │
│    WALLET_DISCONNECT                           │
│  ]                                             │
│                                                │
│  callback only called for these events         │
└────────────────────────────────────────────────┘
```

### Usage Examples

#### Global Event Listener
```typescript
import {
  WalletEventListener,
  WalletConnectorEventType
} from '@jhseong7/wallet-connector';

WalletEventListener.addEventListener('my-app', (eventType, payload) => {
  switch (eventType) {
    case WalletConnectorEventType.WALLET_CONNECT:
      console.log('Wallet connected:', payload.walletType);
      break;

    case WalletConnectorEventType.WALLET_DISCONNECT:
      console.log('Wallet disconnected');
      break;

    case WalletConnectorEventType.WALLET_CHANGE_ADDRESS:
      console.log('Address changed:', payload.address);
      console.log('Previous address:', payload.previousAddress);
      break;

    case WalletConnectorEventType.ERROR_WRONG_NETWORK:
      console.error('Wrong network:', payload.message);
      break;
  }
});
```

#### Filtered Event Listener
```typescript
// Only listen to connection events
WalletEventListener.addEventListenerForEvent(
  'connection-handler',
  [
    WalletConnectorEventType.WALLET_CONNECT,
    WalletConnectorEventType.WALLET_DISCONNECT
  ],
  (eventType, payload) => {
    if (eventType === WalletConnectorEventType.WALLET_CONNECT) {
      // Handle connection
    } else {
      // Handle disconnection
    }
  }
);
```

#### React Integration
```typescript
import { useEffect } from 'react';
import { WalletEventListener } from '@jhseong7/wallet-connector';

function WalletListener() {
  useEffect(() => {
    const handleEvent = (type, payload) => {
      // Update React state based on events
    };

    WalletEventListener.addEventListener('react-app', handleEvent);

    return () => {
      WalletEventListener.removeEventListener('react-app');
    };
  }, []);

  return <div>Listening to wallet events...</div>;
}
```

---

## Connectors

**Location**: `src/connector/`

**Purpose**: Implement wallet-specific logic while maintaining unified interface.

### Connector Hierarchy

```
                  IWalletConnector
                        │
           ┌────────────┴────────────┐
           ▼                         ▼
  EthereumConnector          KlaytnConnector
  (Web3-based)               (Caver-based)
           │                         │
     ┌─────┴─────┐            ┌─────┴─────┐
     ▼           ▼            ▼           ▼
Metamask    Coinbase      Kaikas    DcentKlaytn
Connector   Connector     Connector  Connector
     │
     ▼
DcentEthereum
Connector

                KlipConnector
            (Standalone, REST API)

            WalletConnectConnector
            (WalletConnect Protocol)
```

### Base Connector Classes

#### **EthereumConnector**

```typescript
abstract class EthereumConnector extends BaseChangeEventHandler {
  protected web3: Web3;
  protected provider: Ethereum;

  // Common Ethereum operations
  async activate(): Promise<void>
  async sendTransaction(data: ITransactionData): Promise<ITransactionResult>
  async sign(message: string): Promise<string>
  encodeContract(abi, address): IContract

  // Provider setup
  protected abstract initProvider(): void
}
```

**Characteristics**:
- Uses Web3.js library
- ERC-1193 provider standard
- `window.ethereum` or custom provider
- Event: `accountsChanged`, `chainChanged`

#### **KlaytnConnector**

```typescript
abstract class KlaytnConnector extends BaseChangeEventHandler {
  protected caver: Caver;
  protected provider: Klaytn;

  // Common Klaytn operations
  async activate(): Promise<void>
  async sendTransaction(data: ITransactionData): Promise<ITransactionResult>
  async sign(message: string): Promise<string>
  encodeContract(abi, address): IContract

  // Provider setup
  protected abstract initProvider(): void
}
```

**Characteristics**:
- Uses Caver.js library
- Similar to ERC-1193 but Klaytn-specific
- `window.klaytn` provider
- Event: `accountsChanged`, `networkChanged`

### Connector Types by Interaction Method

```
┌─────────────────────────────────────────────────┐
│  Extension Connectors                           │
│  (Browser extension injection)                  │
│                                                 │
│  Implements: IExtensionConnector                │
│  • hasExtension(): boolean                      │
│  • getInstallLink(): string                     │
│                                                 │
│  Examples: Metamask, Kaikas, Coinbase           │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  QR Code Connectors                             │
│  (Scan QR to connect)                           │
│                                                 │
│  Implements: IQRConnector                       │
│  • qrCode: string                               │
│  • setQrCodeSetCallback(cb)                     │
│  • abortPendingActivation()                     │
│                                                 │
│  Examples: Klip, WalletConnect                  │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  Deep Link Connectors                           │
│  (Mobile app deep links)                        │
│                                                 │
│  Implements: IDeepLinkConnector                 │
│  • deeplink: string                             │
│  • setDeeplinkSetCallback(cb)                   │
│  • abortPendingActivation()                     │
│                                                 │
│  Examples: Klip, Kaikas Mobile, Metamask Mobile │
└─────────────────────────────────────────────────┘
```

### Klip Connector (Unique Architecture)

Klip is different - it's a **server-side wallet** using REST API:

```mermaid
sequenceDiagram
    participant App
    participant KlipConnector
    participant KlipAPI
    participant User

    App->>KlipConnector: activate()
    KlipConnector->>KlipAPI: POST /prepare (get request key)
    KlipAPI-->>KlipConnector: { request_key, expiration_time }

    KlipConnector->>KlipConnector: Generate QR & Deeplink
    KlipConnector->>App: Emit qrCode & deeplink

    User->>KlipAPI: Scan QR / Click deeplink
    User->>KlipAPI: Approve in Klip app

    loop Every 1 second (max 300s)
        KlipConnector->>KlipAPI: GET /result?request_key=xxx
        alt Not ready
            KlipAPI-->>KlipConnector: { status: "prepared" }
        else Completed
            KlipAPI-->>KlipConnector: { status: "completed", result: {...} }
            KlipConnector->>App: onComplete(result)
        else Canceled
            KlipAPI-->>KlipConnector: { status: "canceled" }
            KlipConnector->>App: onCancel()
        end
    end
```

**Klip Methods**:
```typescript
class KlipConnector implements IQRConnector, IDeepLinkConnector {
  // Initiate operation
  async activate(): Promise<void> {
    const { request_key } = await this.requestPrepare();
    this.startPolling(request_key);
  }

  // Polling mechanism
  private async startPolling(requestKey: string): Promise<void> {
    const interval = setInterval(async () => {
      const result = await this.getResult(requestKey);

      if (result.status === 'completed') {
        clearInterval(interval);
        this.onComplete(result.data);
      }
    }, 1000);
  }

  // Abort ongoing operation
  abortPendingActivation(): void {
    clearInterval(this.pollingInterval);
  }
}
```

### Contract Interaction

All connectors provide contract encoding:

```typescript
// Get contract instance
const contract = connector.encodeContract(
  [
    {
      type: 'function',
      name: 'transfer',
      inputs: [
        { name: 'to', type: 'address' },
        { name: 'amount', type: 'uint256' }
      ]
    }
  ],
  '0x...'  // Contract address
);

// Call contract method
const txResult = await contract.methods.transfer(
  '0x recipient',
  '1000000000000000000'
).send({ from: currentAddress });
```

---

## Contract Encoders

**Location**: `src/contract/`

**Purpose**: Provide unified contract interface abstracting Web3 and Caver differences.

### Architecture

```
┌──────────────────────────────────────────┐
│         IContractEncoder                 │
│         (Interface)                      │
│                                          │
│  encodeContract(abi, address)            │
│    → Returns: IContract                  │
└──────────┬───────────────────────────────┘
           │
     ┌─────┴──────┐
     ▼            ▼
┌─────────┐  ┌─────────┐
│  Web3   │  │  Caver  │
│Contract │  │Contract │
│Encoder  │  │Encoder  │
└─────────┘  └─────────┘
     │            │
     ▼            ▼
┌─────────┐  ┌─────────┐
│  Web3   │  │  Caver  │
│ Library │  │ Library │
└─────────┘  └─────────┘
```

### Why Separate Encoders?

Web3 and Caver have **incompatible ABI formats**:

```typescript
// Web3 ABI format
{
  type: 'function',
  name: 'transfer',
  inputs: [{ name: 'to', type: 'address', internalType: 'address' }],
  outputs: [{ name: '', type: 'bool', internalType: 'bool' }],
  stateMutability: 'nonpayable'
}

// Caver ABI format (similar but with subtle differences)
{
  type: 'function',
  name: 'transfer',
  inputs: [{ name: '_to', type: 'address' }],
  outputs: [{ name: 'success', type: 'bool' }],
  constant: false,
  payable: false
}
```

**Solution**: Unified ABI format converted to library-specific format:

```typescript
// Library-agnostic format
export interface IABIItem {
  type: 'function' | 'constructor' | 'event' | 'fallback';
  name?: string;
  inputs?: IABIInput[];
  outputs?: IABIOutput[];
  stateMutability?: 'pure' | 'view' | 'nonpayable' | 'payable';
}

// Converters
Web3ContractEncoder.convertABI(libraryAgnostic) → Web3 format
CaverContractEncoder.convertABI(libraryAgnostic) → Caver format
```

### Usage

```typescript
// In Ethereum connector
encodeContract(abi: IABIItem[], address: string): IContract {
  const encoder = new Web3ContractEncoder(this.web3);
  return encoder.encodeContract(abi, address);
}

// In Klaytn connector
encodeContract(abi: IABIItem[], address: string): IContract {
  const encoder = new CaverContractEncoder(this.caver);
  return encoder.encodeContract(abi, address);
}
```

The returned `IContract` has identical interface regardless of underlying library!

---

## Configuration

**Location**: `src/config/config.ts`

**Purpose**: Global configuration singleton used across all components.

### Structure

```typescript
interface ConfigOptions {
  baseUrl?: string;        // DApp URL (for deep links)
  appName?: string;        // App name shown in wallets
  appLogoUrl?: string;     // Logo URL for wallet UIs
  jsonRpcUrl?: string;     // Blockchain RPC endpoint
  chainId?: number;        // Default chain ID
}

class Config {
  private static instance: Config;
  private options: ConfigOptions = {};

  static initialize(options: ConfigOptions): Config
  static getInstance(): Config

  get baseUrl(): string
  get appName(): string
  // ... other getters
}
```

### Usage in Components

```typescript
// Klip uses baseUrl for deep links
class KlipConnector {
  private generateDeeplink(requestKey: string): string {
    const baseUrl = Config.getInstance().baseUrl;
    return `kakaotalk://klipwallet/open?url=${baseUrl}...`;
  }
}

// WalletConnect uses appName and appLogoUrl
class WalletConnectConnector {
  private initializeProvider(): void {
    this.provider = new WalletConnectProvider({
      rpc: { [chainId]: Config.getInstance().jsonRpcUrl },
      chainId: Config.getInstance().chainId,
      qrcodeModal: QRCodeModal,
      qrcodeModalOptions: {
        mobileLinks: [],
        desktopLinks: [],
        appName: Config.getInstance().appName,
        appLogoUrl: Config.getInstance().appLogoUrl
      }
    });
  }
}
```

---

## Utility Modules

### ChainUtil

**Location**: `src/util/chain-util.ts`

Helper functions for chain-related operations:

```typescript
class ChainUtil {
  // Convert chain ID to ChainType enum
  static getChainTypeFromChainId(chainId: number): ChainType {
    switch (chainId) {
      case 1: return ChainType.ETHEREUM;
      case 8217: return ChainType.KLAYTN;
      case 137: return ChainType.POLYGON;
      // ...
    }
  }

  // Get chain name for display
  static getChainName(chainType: ChainType): string

  // Validate chain ID
  static isValidChainId(chainId: number): boolean
}
```

### SessionStorageHelper

**Location**: `src/util/session-storage-helper.ts`

Provides session storage with expiry:

```typescript
class SessionStorageHelper {
  // Save with TTL
  static setItem<T>(key: string, value: T, expiryMs?: number): void {
    const item = {
      data: value,
      expiry: Date.now() + (expiryMs || 6 * 60 * 60 * 1000)  // 6 hours default
    };
    sessionStorage.setItem(key, JSON.stringify(item));
  }

  // Get and check expiry
  static getItem<T>(key: string): T | null {
    const item = JSON.parse(sessionStorage.getItem(key));

    if (!item) return null;
    if (Date.now() > item.expiry) {
      sessionStorage.removeItem(key);
      return null;
    }

    return item.data;
  }

  // Clear
  static removeItem(key: string): void
}
```

**Usage in WalletManager**:
```typescript
// Save wallet state
private saveWalletState(): void {
  SessionStorageHelper.setItem('wallet-state', {
    address: this._walletConnector.currentAddress,
    chainId: this._walletConnector.chainId,
    walletType: this._walletType,
    chainType: this._chainType
  });
}

// Restore on page load
private restoreWalletState(): void {
  const state = SessionStorageHelper.getItem('wallet-state');
  if (state) {
    // Restore connection
  }
}
```

---

## Component Interaction Summary

```mermaid
graph TB
    subgraph "High-Level API"
        WM[WalletManager]
        WS[WalletSelector]
        WE[WalletEventListener]
    end

    subgraph "Configuration"
        CFG[Config]
    end

    subgraph "Connectors"
        CONN[Wallet Connectors]
    end

    subgraph "Utilities"
        ENC[Contract Encoders]
        UTIL[ChainUtil]
        SESS[SessionStorage]
    end

    WM -->|Creates via| WS
    WM -->|Emits to| WE
    WM -->|Uses| SESS
    WM -->|Stores| CONN

    WS -->|Instantiates| CONN

    CONN -->|Uses| CFG
    CONN -->|Uses| ENC
    CONN -->|Uses| UTIL
    CONN -->|Emits to| WE

    style WM fill:#fff3e0
    style WS fill:#fff3e0
    style WE fill:#fff3e0
    style CONN fill:#f3e5f5
    style ENC fill:#e8f5e9
    style CFG fill:#e1f5ff
```

---

**Next**: [API Reference](./03-api-reference.md)
