# Integration Guide

## Table of Contents
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Framework Integration](#framework-integration)
- [Common Patterns](#common-patterns)
- [Advanced Usage](#advanced-usage)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)

---

## Installation

### NPM

```bash
npm install @jhseong7/wallet-connector
```

### Yarn

```bash
yarn add @jhseong7/wallet-connector
```

### Peer Dependencies

The library requires these peer dependencies:

```json
{
  "web3": "^1.x.x",
  "caver-js": "^1.x.x"
}
```

Install them if not already present:

```bash
npm install web3 caver-js
```

---

## Quick Start

### Basic Setup

```typescript
// 1. Import necessary modules
import {
  initialize,
  WalletManager,
  WalletSelector,
  WalletEventListener,
  WalletType,
  WalletConnectorEventType
} from '@jhseong7/wallet-connector';

// 2. Initialize the library
initialize({
  appName: 'My DApp',
  appLogoUrl: 'https://my-dapp.com/logo.png',
  jsonRpcUrl: 'https://mainnet.infura.io/v3/YOUR_INFURA_KEY',
  chainId: 1  // Ethereum Mainnet
});

// 3. Initialize WalletManager
WalletManager.initialize({
  targetChainId: 1,              // Require Ethereum Mainnet
  walletAutoConnect: true,       // Auto-reconnect on reload
  autoDisconnectOnChainMismatch: true
});

// 4. Setup event listener
WalletEventListener.addEventListener('app', (eventType, payload) => {
  console.log('Wallet event:', eventType, payload);
});
```

### Connecting a Wallet

```typescript
async function connectWallet(walletType: WalletType) {
  try {
    // Get connector instance
    const connector = WalletSelector.getByWalletType(walletType);

    // Activate wallet
    await connector.activate();

    // Register with manager
    WalletManager.getInstance().setWalletConnector(connector);

    console.log('Connected!');
    console.log('Address:', connector.currentAddress);
    console.log('Chain ID:', connector.chainId);

    return connector;
  } catch (error) {
    console.error('Failed to connect:', error);
    throw error;
  }
}

// Usage
connectWallet(WalletType.METAMASK);
```

### Disconnecting

```typescript
function disconnectWallet() {
  WalletManager.getInstance().disconnectWallet();
  console.log('Disconnected');
}
```

---

## Framework Integration

### React Integration

#### Using Hooks

```typescript
// hooks/useWallet.ts
import { useState, useEffect, useCallback } from 'react';
import {
  WalletManager,
  WalletSelector,
  WalletEventListener,
  WalletType,
  WalletConnectorEventType,
  IWalletConnector
} from '@jhseong7/wallet-connector';

interface WalletState {
  connector: IWalletConnector | null;
  address: string | null;
  chainId: number | null;
  walletType: WalletType | null;
  isConnected: boolean;
}

export function useWallet() {
  const [state, setState] = useState<WalletState>({
    connector: null,
    address: null,
    chainId: null,
    walletType: null,
    isConnected: false
  });

  // Update state from WalletManager
  const updateState = useCallback(() => {
    const manager = WalletManager.getInstance();
    const connector = manager.walletConnector;

    setState({
      connector,
      address: connector?.currentAddress || null,
      chainId: connector?.chainId ? Number(connector.chainId) : null,
      walletType: manager.walletType,
      isConnected: !!connector
    });
  }, []);

  // Setup event listeners
  useEffect(() => {
    // Initial state
    updateState();

    // Listen to wallet events
    const handleWalletEvent = (eventType: WalletConnectorEventType) => {
      switch (eventType) {
        case WalletConnectorEventType.WALLET_CONNECT:
        case WalletConnectorEventType.WALLET_DISCONNECT:
        case WalletConnectorEventType.WALLET_CHANGE_ADDRESS:
        case WalletConnectorEventType.WALLET_CHANGE_CHAIN:
          updateState();
          break;
      }
    };

    WalletEventListener.addEventListener('useWallet', handleWalletEvent);

    return () => {
      WalletEventListener.removeEventListener('useWallet');
    };
  }, [updateState]);

  // Connect wallet
  const connect = useCallback(async (walletType: WalletType) => {
    try {
      const connector = WalletSelector.getByWalletType(walletType);
      await connector.activate();
      WalletManager.getInstance().setWalletConnector(connector);
    } catch (error) {
      console.error('Connection failed:', error);
      throw error;
    }
  }, []);

  // Disconnect wallet
  const disconnect = useCallback(() => {
    WalletManager.getInstance().disconnectWallet();
  }, []);

  return {
    ...state,
    connect,
    disconnect
  };
}
```

#### Component Usage

```typescript
// components/WalletButton.tsx
import React from 'react';
import { useWallet } from '../hooks/useWallet';
import { WalletType } from '@jhseong7/wallet-connector';

export function WalletButton() {
  const { isConnected, address, connect, disconnect } = useWallet();
  const [isConnecting, setIsConnecting] = React.useState(false);

  const handleConnect = async () => {
    setIsConnecting(true);
    try {
      await connect(WalletType.METAMASK);
    } catch (error) {
      alert('Failed to connect wallet');
    } finally {
      setIsConnecting(false);
    }
  };

  if (isConnected) {
    return (
      <div>
        <span>
          {address?.slice(0, 6)}...{address?.slice(-4)}
        </span>
        <button onClick={disconnect}>Disconnect</button>
      </div>
    );
  }

  return (
    <button onClick={handleConnect} disabled={isConnecting}>
      {isConnecting ? 'Connecting...' : 'Connect Wallet'}
    </button>
  );
}
```

#### Wallet Selection Modal

```typescript
// components/WalletModal.tsx
import React from 'react';
import { useWallet } from '../hooks/useWallet';
import { WalletType, WalletSelector, ChainType } from '@jhseong7/wallet-connector';

interface WalletModalProps {
  isOpen: boolean;
  onClose: () => void;
  chainType: ChainType;
}

export function WalletModal({ isOpen, onClose, chainType }: WalletModalProps) {
  const { connect } = useWallet();
  const [connecting, setConnecting] = React.useState<WalletType | null>(null);

  if (!isOpen) return null;

  // Get compatible wallets for the chain
  const walletTypes = WalletSelector.getByChainType(chainType);

  const handleConnect = async (walletType: WalletType) => {
    setConnecting(walletType);
    try {
      await connect(walletType);
      onClose();
    } catch (error) {
      console.error('Connection failed:', error);
    } finally {
      setConnecting(null);
    }
  };

  const walletNames = {
    [WalletType.METAMASK]: 'MetaMask',
    [WalletType.KAIKAS]: 'Kaikas',
    [WalletType.KLIP]: 'Klip',
    [WalletType.COINBASE]: 'Coinbase Wallet',
    // ... other wallets
  };

  return (
    <div className="modal">
      <div className="modal-content">
        <h2>Connect Wallet</h2>
        <div className="wallet-list">
          {walletTypes.map(walletType => (
            <button
              key={walletType}
              onClick={() => handleConnect(walletType)}
              disabled={connecting !== null}
            >
              {walletNames[walletType]}
              {connecting === walletType && ' (Connecting...)'}
            </button>
          ))}
        </div>
        <button onClick={onClose}>Cancel</button>
      </div>
    </div>
  );
}
```

### Vue Integration

```typescript
// composables/useWallet.ts
import { ref, onMounted, onUnmounted, computed } from 'vue';
import {
  WalletManager,
  WalletSelector,
  WalletEventListener,
  WalletType,
  WalletConnectorEventType,
  IWalletConnector
} from '@jhseong7/wallet-connector';

export function useWallet() {
  const connector = ref<IWalletConnector | null>(null);
  const address = ref<string | null>(null);
  const chainId = ref<number | null>(null);
  const walletType = ref<WalletType | null>(null);

  const isConnected = computed(() => !!connector.value);

  const updateState = () => {
    const manager = WalletManager.getInstance();
    connector.value = manager.walletConnector;
    address.value = connector.value?.currentAddress || null;
    chainId.value = connector.value?.chainId ? Number(connector.value.chainId) : null;
    walletType.value = manager.walletType;
  };

  const connect = async (type: WalletType) => {
    const walletConnector = WalletSelector.getByWalletType(type);
    await walletConnector.activate();
    WalletManager.getInstance().setWalletConnector(walletConnector);
  };

  const disconnect = () => {
    WalletManager.getInstance().disconnectWallet();
  };

  onMounted(() => {
    updateState();

    WalletEventListener.addEventListener('vue-app', (eventType) => {
      if ([
        WalletConnectorEventType.WALLET_CONNECT,
        WalletConnectorEventType.WALLET_DISCONNECT,
        WalletConnectorEventType.WALLET_CHANGE_ADDRESS,
        WalletConnectorEventType.WALLET_CHANGE_CHAIN
      ].includes(eventType)) {
        updateState();
      }
    });
  });

  onUnmounted(() => {
    WalletEventListener.removeEventListener('vue-app');
  });

  return {
    connector,
    address,
    chainId,
    walletType,
    isConnected,
    connect,
    disconnect
  };
}
```

### MobX Integration

```typescript
// stores/WalletStore.ts
import { makeAutoObservable, reaction } from 'mobx';
import {
  WalletManager,
  WalletSelector,
  WalletEventListener,
  WalletType,
  WalletConnectorEventType,
  IWalletConnector
} from '@jhseong7/wallet-connector';

class WalletStore {
  connector: IWalletConnector | null = null;
  address: string | null = null;
  chainId: number | null = null;
  walletType: WalletType | null = null;

  constructor() {
    makeAutoObservable(this);

    // Initialize with MobX support
    WalletManager.initialize({
      targetChainId: 1,
      walletAutoConnect: true,
      useAsMobxStore: true  // Enable MobX reactivity
    });

    // Setup event listeners
    WalletEventListener.addEventListener('mobx-store', () => {
      this.updateState();
    });

    // React to WalletManager changes
    const manager = WalletManager.getInstance();
    reaction(
      () => manager.walletConnector,
      () => this.updateState()
    );

    this.updateState();
  }

  updateState() {
    const manager = WalletManager.getInstance();
    this.connector = manager.walletConnector;
    this.address = this.connector?.currentAddress || null;
    this.chainId = this.connector?.chainId ? Number(this.connector.chainId) : null;
    this.walletType = manager.walletType;
  }

  async connect(walletType: WalletType) {
    const connector = WalletSelector.getByWalletType(walletType);
    await connector.activate();
    WalletManager.getInstance().setWalletConnector(connector);
  }

  disconnect() {
    WalletManager.getInstance().disconnectWallet();
  }

  get isConnected(): boolean {
    return !!this.connector;
  }

  get shortAddress(): string | null {
    if (!this.address) return null;
    return `${this.address.slice(0, 6)}...${this.address.slice(-4)}`;
  }
}

export const walletStore = new WalletStore();
```

---

## Common Patterns

### Pattern 1: Multi-Wallet Selection

```typescript
import { WalletSelector, WalletType, ChainType } from '@jhseong7/wallet-connector';

async function showWalletModal(targetChain: ChainType) {
  // Get compatible wallets
  const compatibleWallets = WalletSelector.getByChainType(targetChain);

  // Display options to user
  console.log('Available wallets:', compatibleWallets);

  // User selects one
  const selectedType = await userSelection(compatibleWallets);

  // Connect
  const connector = WalletSelector.getByWalletType(selectedType);
  await connector.activate();

  return connector;
}
```

### Pattern 2: Handling QR Code Wallets

```typescript
import { WalletSelector, WalletType } from '@jhseong7/wallet-connector';

async function connectKlip() {
  const klip = WalletSelector.getByWalletType(WalletType.KLIP);

  // Setup QR code callback
  klip.setQrCodeSetCallback((qrCode: string, deeplink: string) => {
    // Display QR code in UI
    displayQRCode(qrCode);

    // Or provide deep link button for mobile
    displayDeepLinkButton(deeplink);
  });

  // Activate (generates QR and starts polling)
  try {
    await klip.activate();
    console.log('Klip connected!');
  } catch (error) {
    console.error('Klip connection failed:', error);
  }
}

// User can abort while waiting
function cancelKlipConnection() {
  const klip = WalletSelector.getByWalletType(WalletType.KLIP);
  klip.abortPendingActivation();
}
```

### Pattern 3: Transaction with Loading State

```typescript
import { WalletManager } from '@jhseong7/wallet-connector';

async function sendTransaction(to: string, value: string) {
  const connector = WalletManager.getInstance().walletConnector;
  if (!connector) {
    throw new Error('Wallet not connected');
  }

  try {
    // Show loading
    setLoading(true);
    setStatus('Waiting for wallet approval...');

    // Send transaction
    const result = await connector.sendTransaction({
      to,
      value,
      gas: 21000
    });

    setStatus('Transaction sent! Waiting for confirmation...');
    console.log('TX Hash:', result.transactionHash);

    // Wait for receipt
    setStatus('Transaction confirmed!');
    console.log('Receipt:', result.receipt);

    return result;
  } catch (error) {
    setStatus('Transaction failed');
    throw error;
  } finally {
    setLoading(false);
  }
}
```

### Pattern 4: Contract Interaction

```typescript
import { WalletManager } from '@jhseong7/wallet-connector';

// ERC-20 Token ABI (simplified)
const ERC20_ABI = [
  {
    type: 'function',
    name: 'balanceOf',
    inputs: [{ name: 'account', type: 'address' }],
    outputs: [{ name: '', type: 'uint256' }],
    stateMutability: 'view'
  },
  {
    type: 'function',
    name: 'transfer',
    inputs: [
      { name: 'recipient', type: 'address' },
      { name: 'amount', type: 'uint256' }
    ],
    outputs: [{ name: '', type: 'bool' }],
    stateMutability: 'nonpayable'
  }
];

class TokenService {
  private tokenAddress: string;

  constructor(tokenAddress: string) {
    this.tokenAddress = tokenAddress;
  }

  // Get token balance
  async getBalance(address: string): Promise<string> {
    const connector = WalletManager.getInstance().walletConnector;
    if (!connector) throw new Error('Wallet not connected');

    const contract = connector.encodeContract(ERC20_ABI, this.tokenAddress);
    const balance = await contract.methods.balanceOf(address).call();

    return balance;
  }

  // Transfer tokens
  async transfer(to: string, amount: string): Promise<string> {
    const connector = WalletManager.getInstance().walletConnector;
    if (!connector) throw new Error('Wallet not connected');

    const contract = connector.encodeContract(ERC20_ABI, this.tokenAddress);

    const result = await contract.methods.transfer(to, amount).send({
      from: connector.currentAddress,
      gas: 100000
    });

    return result.transactionHash;
  }
}

// Usage
const usdtService = new TokenService('0xdac17f958d2ee523a2206206994597c13d831ec7');
const balance = await usdtService.getBalance(myAddress);
const txHash = await usdtService.transfer(recipientAddress, '1000000');  // 1 USDT
```

### Pattern 5: Chain Switching

```typescript
import { WalletManager, WalletEventListener, WalletConnectorEventType } from '@jhseong7/wallet-connector';

// Listen for chain changes
WalletEventListener.addEventListenerForEvent(
  'chain-monitor',
  [WalletConnectorEventType.WALLET_CHANGE_CHAIN],
  (eventType, payload) => {
    console.log('Chain changed to:', payload.chainId);

    // Handle chain change
    if (payload.chainId !== expectedChainId) {
      showChainWarning();
    }
  }
);

// Request chain switch (for supported wallets)
async function switchChain(chainId: number) {
  const connector = WalletManager.getInstance().walletConnector;
  if (!connector) return;

  try {
    // This uses the provider's wallet_switchEthereumChain method
    await (connector as any).provider.request({
      method: 'wallet_switchEthereumChain',
      params: [{ chainId: `0x${chainId.toString(16)}` }]
    });
  } catch (error: any) {
    // Chain not added to wallet
    if (error.code === 4902) {
      await addChainToWallet(chainId);
    }
  }
}
```

---

## Advanced Usage

### Custom Event Handling

```typescript
import { WalletEventListener, WalletConnectorEventType } from '@jhseong7/wallet-connector';

class WalletAnalytics {
  constructor() {
    WalletEventListener.addEventListener('analytics', (eventType, payload) => {
      this.trackEvent(eventType, payload);
    });
  }

  private trackEvent(eventType: WalletConnectorEventType, payload: any) {
    switch (eventType) {
      case WalletConnectorEventType.WALLET_CONNECT:
        this.trackConnection(payload);
        break;
      case WalletConnectorEventType.WALLET_DISCONNECT:
        this.trackDisconnection();
        break;
      case WalletConnectorEventType.ERROR_USER_DENIED:
        this.trackUserRejection();
        break;
      // ... other events
    }
  }

  private trackConnection(payload: any) {
    // Send to analytics service
    console.log('User connected wallet:', payload.walletType);
  }

  private trackDisconnection() {
    console.log('User disconnected wallet');
  }

  private trackUserRejection() {
    console.log('User rejected connection');
  }
}

// Initialize
new WalletAnalytics();
```

### Session Persistence Customization

```typescript
// The library uses session storage by default with 6-hour expiry
// You can implement custom persistence if needed

import { WalletManager } from '@jhseong7/wallet-connector';

class CustomPersistence {
  private storageKey = 'wallet-state';

  saveState() {
    const manager = WalletManager.getInstance();
    const connector = manager.walletConnector;

    if (connector) {
      const state = {
        address: connector.currentAddress,
        chainId: connector.chainId,
        walletType: manager.walletType,
        timestamp: Date.now()
      };

      // Use localStorage for longer persistence
      localStorage.setItem(this.storageKey, JSON.stringify(state));
    }
  }

  // Note: You'll need to manually restore this state
  // The built-in auto-connect uses session storage
}
```

### Multi-Chain Support

```typescript
import { WalletManager, WalletSelector, ChainType, WalletType } from '@jhseong7/wallet-connector';

class MultiChainWallet {
  private managers: Map<ChainType, WalletManager> = new Map();

  async connectToChain(chain: ChainType, walletType: WalletType) {
    // Get or create manager for this chain
    let manager = this.managers.get(chain);
    if (!manager) {
      manager = WalletManager.initialize({
        targetChainId: this.getChainId(chain),
        walletAutoConnect: false
      });
      this.managers.set(chain, manager);
    }

    // Connect wallet
    const connector = WalletSelector.getByWalletType(walletType);
    await connector.activate();
    manager.setWalletConnector(connector);
  }

  getConnector(chain: ChainType) {
    return this.managers.get(chain)?.walletConnector;
  }

  private getChainId(chain: ChainType): number {
    switch (chain) {
      case ChainType.ETHEREUM: return 1;
      case ChainType.POLYGON: return 137;
      case ChainType.KLAYTN: return 8217;
      default: return 1;
    }
  }
}
```

---

## Error Handling

### Error Types

```typescript
import {
  WalletEventListener,
  WalletConnectorEventType
} from '@jhseong7/wallet-connector';

// Setup error listener
WalletEventListener.addEventListenerForEvent(
  'error-handler',
  [
    WalletConnectorEventType.ERROR_PROVIDER_NOT_FOUND,
    WalletConnectorEventType.ERROR_USER_DENIED,
    WalletConnectorEventType.ERROR_WRONG_NETWORK,
    WalletConnectorEventType.ERROR_UNLOCK_REQUIRED,
    WalletConnectorEventType.ERROR_TRANSACTION_FAILED,
    WalletConnectorEventType.ERROR_UNKNOWN
  ],
  (eventType, payload) => {
    handleError(eventType, payload);
  }
);

function handleError(eventType: WalletConnectorEventType, payload: any) {
  switch (eventType) {
    case WalletConnectorEventType.ERROR_PROVIDER_NOT_FOUND:
      showMessage('Wallet extension not found. Please install it.');
      break;

    case WalletConnectorEventType.ERROR_USER_DENIED:
      showMessage('Connection rejected by user');
      break;

    case WalletConnectorEventType.ERROR_WRONG_NETWORK:
      showMessage('Please switch to the correct network');
      break;

    case WalletConnectorEventType.ERROR_UNLOCK_REQUIRED:
      showMessage('Please unlock your wallet');
      break;

    case WalletConnectorEventType.ERROR_TRANSACTION_FAILED:
      showMessage(`Transaction failed: ${payload.message}`);
      break;

    default:
      showMessage(`Error: ${payload.message}`);
  }
}
```

### Try-Catch Patterns

```typescript
async function safeConnect(walletType: WalletType) {
  try {
    const connector = WalletSelector.getByWalletType(walletType);
    await connector.activate();
    WalletManager.getInstance().setWalletConnector(connector);
    return { success: true };
  } catch (error: any) {
    // Parse error
    if (error.code === 4001) {
      return { success: false, reason: 'USER_REJECTED' };
    } else if (error.code === -32002) {
      return { success: false, reason: 'REQUEST_PENDING' };
    } else {
      return { success: false, reason: 'UNKNOWN', error };
    }
  }
}

// Usage
const result = await safeConnect(WalletType.METAMASK);
if (!result.success) {
  console.error('Connection failed:', result.reason);
}
```

---

## Best Practices

### 1. Always Check Connection State

```typescript
async function sendTransaction(txData: any) {
  const connector = WalletManager.getInstance().walletConnector;

  // Check connection
  if (!connector) {
    throw new Error('Wallet not connected');
  }

  // Check wallet is unlocked
  const unlocked = await connector.isUnlocked();
  if (!unlocked) {
    throw new Error('Please unlock your wallet');
  }

  // Proceed with transaction
  return await connector.sendTransaction(txData);
}
```

### 2. Cleanup Event Listeners

```typescript
// React example
useEffect(() => {
  WalletEventListener.addEventListener('component-id', handleEvent);

  return () => {
    // Always cleanup!
    WalletEventListener.removeEventListener('component-id');
  };
}, []);
```

### 3. Handle Auto-Reconnect Properly

```typescript
import { WalletEventListener, WalletConnectorEventType } from '@jhseong7/wallet-connector';

// Listen for auto-reconnect
WalletEventListener.addEventListenerForEvent(
  'auto-reconnect-handler',
  [
    WalletConnectorEventType.WALLET_AUTO_CONNECTED,
    WalletConnectorEventType.ERROR_UNLOCK_REQUIRED
  ],
  (eventType, payload) => {
    if (eventType === WalletConnectorEventType.WALLET_AUTO_CONNECTED) {
      console.log('Wallet auto-reconnected!');
      // Update UI
    } else {
      console.log('Auto-reconnect failed - wallet locked');
      // Show unlock prompt
    }
  }
);
```

### 4. Use TypeScript for Type Safety

```typescript
import type {
  IWalletConnector,
  ITransactionData,
  ITransactionResult,
  WalletType
} from '@jhseong7/wallet-connector';

async function typeSafeTransaction(
  connector: IWalletConnector,
  data: ITransactionData
): Promise<ITransactionResult> {
  // TypeScript ensures correct types
  return await connector.sendTransaction(data);
}
```

### 5. Provide User Feedback

```typescript
async function connectWithFeedback(walletType: WalletType) {
  showLoading('Connecting wallet...');

  try {
    const connector = WalletSelector.getByWalletType(walletType);

    showLoading('Please approve in your wallet...');
    await connector.activate();

    WalletManager.getInstance().setWalletConnector(connector);

    showSuccess('Wallet connected!');
  } catch (error) {
    showError('Failed to connect wallet');
  } finally {
    hideLoading();
  }
}
```

### 6. Handle Chain Mismatches

```typescript
import { WalletManager } from '@jhseong7/wallet-connector';

async function ensureCorrectChain(targetChainId: number) {
  const connector = WalletManager.getInstance().walletConnector;
  if (!connector) return false;

  const currentChainId = Number(connector.chainId);

  if (currentChainId !== targetChainId) {
    // Request chain switch
    try {
      await switchToChain(targetChainId);
      return true;
    } catch (error) {
      console.error('Failed to switch chain:', error);
      return false;
    }
  }

  return true;
}
```

---

**Next**: [Design Patterns](./05-design-patterns.md)
