# API Reference

## Table of Contents
- [Initialization](#initialization)
- [WalletManager API](#walletmanager-api)
- [WalletSelector API](#walletselector-api)
- [WalletEventListener API](#walleteventlistener-api)
- [IWalletConnector Interface](#iwalletconnector-interface)
- [Contract Interface](#contract-interface)
- [Type Definitions](#type-definitions)
- [Events](#events)

---

## Initialization

### `initialize(options)`

Initialize the wallet connector library with global configuration.

```typescript
import { initialize } from '@jhseong7/wallet-connector';

function initialize(options: ConfigOptions): void
```

#### Parameters

```typescript
interface ConfigOptions {
  baseUrl?: string;        // DApp base URL (for deep links)
  appName?: string;        // Application name
  appLogoUrl?: string;     // Application logo URL
  jsonRpcUrl?: string;     // JSON-RPC endpoint URL
  chainId?: number;        // Default chain ID
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | No | Base URL of your DApp. Used for generating deep links (e.g., Klip). Default: `window.location.origin` |
| `appName` | `string` | No | Name of your application. Displayed in wallet UIs (e.g., WalletConnect modal). Default: `'DApp'` |
| `appLogoUrl` | `string` | No | URL to your app's logo. Shown in wallet connection screens. |
| `jsonRpcUrl` | `string` | No | RPC endpoint for blockchain communication. Required for some wallets. |
| `chainId` | `number` | No | Default chain ID to use. Can be overridden per connection. |

#### Example

```typescript
initialize({
  baseUrl: 'https://my-dapp.com',
  appName: 'My DApp',
  appLogoUrl: 'https://my-dapp.com/logo.png',
  jsonRpcUrl: 'https://mainnet.infura.io/v3/YOUR_KEY',
  chainId: 1  // Ethereum Mainnet
});
```

---

## WalletManager API

Central state manager for wallet connections. Singleton pattern.

### Static Methods

#### `WalletManager.initialize(options)`

Initialize the WalletManager singleton with configuration options.

```typescript
static initialize(options: IWalletManagerOptions): WalletManager
```

##### Parameters

```typescript
interface IWalletManagerOptions extends ConfigOptions {
  targetChainId?: number;                    // Required chain ID
  walletAutoConnect?: boolean;               // Enable auto-reconnect
  useAsMobxStore?: boolean;                  // Enable MobX reactivity
  autoDisconnectOnChainMismatch?: boolean;   // Auto-disconnect on wrong chain
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `targetChainId` | `number` | `undefined` | If set, validates that connected wallet is on this chain |
| `walletAutoConnect` | `boolean` | `true` | Automatically restore wallet connection on page reload |
| `useAsMobxStore` | `boolean` | `false` | Make WalletManager observable for MobX |
| `autoDisconnectOnChainMismatch` | `boolean` | `false` | Automatically disconnect if wallet switches to wrong chain |

##### Example

```typescript
WalletManager.initialize({
  targetChainId: 1,              // Require Ethereum Mainnet
  walletAutoConnect: true,       // Auto-reconnect on reload
  autoDisconnectOnChainMismatch: true
});
```

#### `WalletManager.getInstance()`

Get the WalletManager singleton instance.

```typescript
static getInstance(): WalletManager
```

##### Returns
- `WalletManager`: The singleton instance

##### Example

```typescript
const manager = WalletManager.getInstance();
console.log(manager.walletConnector?.currentAddress);
```

### Instance Methods

#### `setWalletConnector(connector)`

Set the active wallet connector. Disconnects previous wallet if any.

```typescript
setWalletConnector(connector: IWalletConnector): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `connector` | `IWalletConnector` | The wallet connector instance to activate |

##### Events Emitted
- `WALLET_CONNECT`: When connector is successfully set

##### Example

```typescript
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
await metamask.activate();

WalletManager.getInstance().setWalletConnector(metamask);
```

#### `setWalletType(type)`

Set the current wallet type.

```typescript
setWalletType(type: WalletType | null): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | `WalletType \| null` | Wallet type enum value or null to clear |

#### `setChainType(chain)`

Set the current chain type.

```typescript
setChainType(chain: ChainType | null): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `chain` | `ChainType \| null` | Chain type enum value or null to clear |

#### `disconnectWallet()`

Disconnect the current wallet and clear state.

```typescript
disconnectWallet(): void
```

##### Events Emitted
- `WALLET_DISCONNECT`: When wallet is successfully disconnected

##### Example

```typescript
WalletManager.getInstance().disconnectWallet();
```

#### `registerOnAddressChange(key, callback)`

Register a callback for address change events.

```typescript
registerOnAddressChange(
  key: string,
  callback: (newAddress: string, prevAddress: string) => void
): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `string` | Unique identifier for this callback |
| `callback` | `function` | Function called when address changes |

##### Example

```typescript
WalletManager.getInstance().registerOnAddressChange(
  'my-component',
  (newAddress, prevAddress) => {
    console.log(`Address changed: ${prevAddress} → ${newAddress}`);
  }
);
```

#### `registerOnNetworkChange(key, callback)`

Register a callback for network/chain change events.

```typescript
registerOnNetworkChange(
  key: string,
  callback: (newChainId: number, prevChainId: number) => void
): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `string` | Unique identifier for this callback |
| `callback` | `function` | Function called when chain changes |

##### Example

```typescript
WalletManager.getInstance().registerOnNetworkChange(
  'my-component',
  (newChain, prevChain) => {
    console.log(`Chain changed: ${prevChain} → ${newChain}`);
  }
);
```

#### `registerOnWalletChange(key, callback)`

Register a callback for any wallet state change.

```typescript
registerOnWalletChange(
  key: string,
  callback: () => void
): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `string` | Unique identifier for this callback |
| `callback` | `function` | Function called on any wallet state change |

##### Example

```typescript
WalletManager.getInstance().registerOnWalletChange('my-component', () => {
  console.log('Wallet state changed');
});
```

#### `unregister(key)`

Remove all callbacks registered with a specific key.

```typescript
unregister(key: string): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `string` | The key used when registering callbacks |

##### Example

```typescript
// Cleanup
WalletManager.getInstance().unregister('my-component');
```

### Instance Properties

#### `walletConnector`

```typescript
get walletConnector(): IWalletConnector | null
```

Get the currently active wallet connector.

##### Returns
- `IWalletConnector | null`: Current connector or null if disconnected

#### `walletType`

```typescript
get walletType(): WalletType | null
```

Get the current wallet type.

##### Returns
- `WalletType | null`: Current wallet type or null

#### `chainType`

```typescript
get chainType(): ChainType | null
```

Get the current chain type.

##### Returns
- `ChainType | null`: Current chain type or null

---

## WalletSelector API

Factory for creating wallet connector instances.

### Static Methods

#### `WalletSelector.getByWalletType(type)`

Get a connector instance for a specific wallet type.

```typescript
static getByWalletType(type: WalletType): IWalletConnector
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | `WalletType` | The wallet type to instantiate |

##### Returns
- `IWalletConnector`: Wallet connector instance (singleton)

##### Throws
- Error if wallet type is not supported

##### Example

```typescript
import { WalletSelector, WalletType } from '@jhseong7/wallet-connector';

const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
const kaikas = WalletSelector.getByWalletType(WalletType.KAIKAS);
const klip = WalletSelector.getByWalletType(WalletType.KLIP);
```

#### `WalletSelector.getByChainType(chain)`

Get list of wallet types compatible with a specific chain.

```typescript
static getByChainType(chain: ChainType): WalletType[]
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `chain` | `ChainType` | The chain type to query |

##### Returns
- `WalletType[]`: Array of compatible wallet types

##### Example

```typescript
import { WalletSelector, ChainType } from '@jhseong7/wallet-connector';

// Get Ethereum wallets
const ethereumWallets = WalletSelector.getByChainType(ChainType.ETHEREUM);
// Returns: [METAMASK, COINBASE, DCENT_ETHEREUM, WALLET_CONNECT]

// Get Klaytn wallets
const klaytnWallets = WalletSelector.getByChainType(ChainType.KLAYTN);
// Returns: [KAIKAS, KAIKAS_MOBILE, KLIP, DCENT_KLAYTN]

// Render wallet options
ethereumWallets.forEach(walletType => {
  const connector = WalletSelector.getByWalletType(walletType);
  // Display in UI
});
```

---

## WalletEventListener API

Event bus for wallet events. Singleton pattern.

### Static Methods

#### `WalletEventListener.addEventListener(id, callback)`

Add a global event listener that receives all events.

```typescript
static addEventListener(
  id: string,
  callback: (eventType: WalletConnectorEventType, payload: any) => void
): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | `string` | Unique identifier for this listener |
| `callback` | `function` | Function called for every event |

##### Example

```typescript
WalletEventListener.addEventListener('app', (eventType, payload) => {
  console.log(`Event: ${eventType}`, payload);
});
```

#### `WalletEventListener.addEventListenerForEvent(id, eventTypes, callback)`

Add a filtered event listener that only receives specified events.

```typescript
static addEventListenerForEvent(
  id: string,
  eventTypes: WalletConnectorEventType[],
  callback: (eventType: WalletConnectorEventType, payload: any) => void
): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | `string` | Unique identifier for this listener |
| `eventTypes` | `WalletConnectorEventType[]` | Array of event types to listen for |
| `callback` | `function` | Function called only for specified events |

##### Example

```typescript
WalletEventListener.addEventListenerForEvent(
  'connection-listener',
  [
    WalletConnectorEventType.WALLET_CONNECT,
    WalletConnectorEventType.WALLET_DISCONNECT
  ],
  (eventType, payload) => {
    if (eventType === WalletConnectorEventType.WALLET_CONNECT) {
      console.log('Connected!');
    } else {
      console.log('Disconnected!');
    }
  }
);
```

#### `WalletEventListener.removeEventListener(id)`

Remove an event listener by ID.

```typescript
static removeEventListener(id: string): void
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | `string` | The listener ID to remove |

##### Example

```typescript
WalletEventListener.removeEventListener('app');
```

---

## IWalletConnector Interface

Common interface implemented by all wallet connectors.

### Properties

#### `chainId`

```typescript
chainId: string | number | undefined
```

Current chain ID of the connected wallet.

#### `currentAddress`

```typescript
currentAddress: string | undefined
```

Current address of the connected wallet.

### Methods

#### `activate()`

Activate/connect the wallet.

```typescript
async activate(): Promise<void>
```

##### Returns
- `Promise<void>`: Resolves when wallet is connected

##### Throws
- `Error`: If activation fails or user rejects

##### Example

```typescript
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);

try {
  await metamask.activate();
  console.log('Connected:', metamask.currentAddress);
} catch (error) {
  console.error('Connection failed:', error);
}
```

#### `sign(message)`

Sign a message with the connected wallet.

```typescript
async sign(
  message: string,
  signType?: SignType
): Promise<string>
```

##### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `message` | `string` | - | Message to sign |
| `signType` | `SignType` | `PERSONAL_SIGN` | Signing method |

##### Returns
- `Promise<string>`: Signature hex string

##### Throws
- `Error`: If signing fails or user rejects

##### Example

```typescript
const signature = await connector.sign('Hello World');
console.log('Signature:', signature);
```

#### `signTypedData(msgParams, signType)`

Sign typed structured data (EIP-712).

```typescript
async signTypedData(
  msgParams: any,
  signType: SignType
): Promise<string>
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `msgParams` | `any` | Typed data object (EIP-712 format) |
| `signType` | `SignType` | Signing method (e.g., `SIGN_TYPED_DATA_V4`) |

##### Returns
- `Promise<string>`: Signature hex string

##### Example

```typescript
const typedData = {
  types: {
    EIP712Domain: [
      { name: 'name', type: 'string' },
      { name: 'version', type: 'string' },
      { name: 'chainId', type: 'uint256' }
    ],
    Message: [
      { name: 'content', type: 'string' }
    ]
  },
  primaryType: 'Message',
  domain: {
    name: 'My DApp',
    version: '1',
    chainId: 1
  },
  message: {
    content: 'Hello'
  }
};

const signature = await connector.signTypedData(
  typedData,
  SignType.SIGN_TYPED_DATA_V4
);
```

#### `sendTransaction(transaction)`

Send a blockchain transaction.

```typescript
async sendTransaction(
  transaction: ITransactionData
): Promise<ITransactionResult>
```

##### Parameters

```typescript
interface ITransactionData {
  to?: string;                    // Recipient address
  value?: string | number;        // Value in wei
  gas?: string | number;          // Gas limit
  gasPrice?: string | number;     // Gas price (legacy)
  maxFeePerGas?: string | number; // EIP-1559 max fee
  maxPriorityFeePerGas?: string | number; // EIP-1559 priority fee
  nonce?: number;                 // Transaction nonce
  chainId?: number;               // Chain ID
  data?: string;                  // Transaction data

  // Contract call parameters
  functionName?: string;          // Function name to call
  params?: any[];                 // Function parameters
  abi?: IABIItem[];              // Contract ABI
}
```

##### Returns

```typescript
interface ITransactionResult {
  transactionHash: string;
  receipt: ITransactionReceipt;
  nativeReceipt: any;  // Web3 or Caver receipt
}
```

##### Example

```typescript
// Simple value transfer
const result = await connector.sendTransaction({
  to: '0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb',
  value: '1000000000000000000',  // 1 ETH in wei
  gas: 21000
});

console.log('Transaction hash:', result.transactionHash);
```

#### `encodeContract(abi, address)`

Get a contract instance for interacting with smart contracts.

```typescript
encodeContract(
  abi: IABIItem[],
  address: string
): IContract
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `abi` | `IABIItem[]` | Contract ABI |
| `address` | `string` | Contract address |

##### Returns
- `IContract`: Contract instance

##### Example

```typescript
const contract = connector.encodeContract(
  [
    {
      type: 'function',
      name: 'transfer',
      inputs: [
        { name: 'to', type: 'address' },
        { name: 'amount', type: 'uint256' }
      ],
      outputs: [{ name: '', type: 'bool' }],
      stateMutability: 'nonpayable'
    }
  ],
  '0x...'  // ERC20 token address
);

// Call contract method
const result = await contract.methods.transfer(
  '0xRecipient...',
  '1000000000000000000'
).send({ from: connector.currentAddress });
```

#### `getBalance(address?)`

Get native token balance (ETH, KLAY, etc.).

```typescript
async getBalance(address?: string): Promise<string>
```

##### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `address` | `string` | `currentAddress` | Address to check balance for |

##### Returns
- `Promise<string>`: Balance in wei as string

##### Example

```typescript
const balance = await connector.getBalance();
console.log('Balance:', balance, 'wei');

// Convert to ether
const ethBalance = parseFloat(balance) / 1e18;
console.log('Balance:', ethBalance, 'ETH');
```

#### `restoreState(address, chainId)`

Restore wallet connection state (used for auto-reconnect).

```typescript
async restoreState(
  address: string,
  chainId: number
): Promise<void>
```

##### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `address` | `string` | Previously connected address |
| `chainId` | `number` | Previously connected chain ID |

##### Returns
- `Promise<void>`: Resolves if restore successful

##### Throws
- `Error`: If restore fails (e.g., wallet locked)

#### `isUnlocked()`

Check if wallet is unlocked and ready to use.

```typescript
async isUnlocked(): Promise<boolean>
```

##### Returns
- `Promise<boolean>`: True if wallet is unlocked

##### Example

```typescript
const unlocked = await connector.isUnlocked();
if (!unlocked) {
  console.log('Please unlock your wallet');
}
```

### Callback Methods

#### `setOnAddressChangeCallback(callback)`

Set callback for address changes.

```typescript
setOnAddressChangeCallback(
  callback: (newAddress: string, prevAddress: string) => void
): void
```

#### `setOnNetworkChangeCallback(callback)`

Set callback for network changes.

```typescript
setOnNetworkChangeCallback(
  callback: (newChainId: number, prevChainId: number) => void
): void
```

---

## Contract Interface

Interface for interacting with smart contracts.

### `IContract`

```typescript
interface IContract {
  methods: {
    [functionName: string]: (...args: any[]) => IContractMethod
  }
}
```

### `IContractMethod`

```typescript
interface IContractMethod {
  call(options?: ICallOptions): Promise<any>
  send(options?: ISendOptions): Promise<ITransactionResult>
  encodeABI(): string
}
```

### Usage

```typescript
const contract = connector.encodeContract(ERC20_ABI, tokenAddress);

// Read data (call)
const balance = await contract.methods.balanceOf(userAddress).call();

// Write data (send transaction)
const result = await contract.methods.transfer(
  recipientAddress,
  amount
).send({
  from: connector.currentAddress,
  gas: 100000
});

// Get encoded data
const encodedData = contract.methods.transfer(
  recipientAddress,
  amount
).encodeABI();
```

---

## Type Definitions

### Enums

#### `WalletType`

```typescript
enum WalletType {
  METAMASK = 'METAMASK',
  KAIKAS = 'KAIKAS',
  KAIKAS_MOBILE = 'KAIKAS_MOBILE',
  KLIP = 'KLIP',
  COINBASE = 'COINBASE',
  DCENT_ETHEREUM = 'DCENT_ETHEREUM',
  DCENT_KLAYTN = 'DCENT_KLAYTN',
  WALLET_CONNECT = 'WALLET_CONNECT'
}
```

#### `ChainType`

```typescript
enum ChainType {
  ETHEREUM = 'ETHEREUM',
  KLAYTN = 'KLAYTN',
  POLYGON = 'POLYGON',
  ARBITRUM = 'ARBITRUM',
  OPTIMISM = 'OPTIMISM'
}
```

#### `SignType`

```typescript
enum SignType {
  PERSONAL_SIGN = 'PERSONAL_SIGN',
  SIGN = 'SIGN',
  SIGN_TYPED_DATA = 'SIGN_TYPED_DATA',
  SIGN_TYPED_DATA_V1 = 'SIGN_TYPED_DATA_V1',
  SIGN_TYPED_DATA_V3 = 'SIGN_TYPED_DATA_V3',
  SIGN_TYPED_DATA_V4 = 'SIGN_TYPED_DATA_V4'
}
```

### Interfaces

#### `ITransactionReceipt`

```typescript
interface ITransactionReceipt {
  transactionHash: string;
  blockHash: string;
  blockNumber: number;
  from: string;
  to: string;
  gasUsed: number;
  cumulativeGasUsed: number;
  status: boolean;
  logs: ILog[];
}
```

#### `IABIItem`

```typescript
interface IABIItem {
  type: 'function' | 'constructor' | 'event' | 'fallback';
  name?: string;
  inputs?: IABIInput[];
  outputs?: IABIOutput[];
  stateMutability?: 'pure' | 'view' | 'nonpayable' | 'payable';
}

interface IABIInput {
  name: string;
  type: string;
  indexed?: boolean;  // For events
}

interface IABIOutput {
  name: string;
  type: string;
}
```

---

## Events

### Event Types

```typescript
enum WalletConnectorEventType {
  // Connection Events
  WALLET_CONNECT = 'WALLET_CONNECT',
  WALLET_DISCONNECT = 'WALLET_DISCONNECT',
  WALLET_AUTO_CONNECTED = 'WALLET_AUTO_CONNECTED',

  // Change Events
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

### Event Payloads

#### Connection Events

```typescript
// WALLET_CONNECT
{
  type: WalletConnectorEventType.WALLET_CONNECT,
  payload: {
    walletType: WalletType,
    address: string,
    chainId: number
  }
}

// WALLET_DISCONNECT
{
  type: WalletConnectorEventType.WALLET_DISCONNECT,
  payload: {}
}

// WALLET_AUTO_CONNECTED
{
  type: WalletConnectorEventType.WALLET_AUTO_CONNECTED,
  payload: {
    walletType: WalletType,
    address: string,
    chainId: number
  }
}
```

#### Change Events

```typescript
// WALLET_CHANGE_ADDRESS
{
  type: WalletConnectorEventType.WALLET_CHANGE_ADDRESS,
  payload: {
    address: string,
    previousAddress: string
  }
}

// WALLET_CHANGE_CHAIN
{
  type: WalletConnectorEventType.WALLET_CHANGE_CHAIN,
  payload: {
    chainId: number,
    previousChainId: number
  }
}

// WALLET_CHANGE
{
  type: WalletConnectorEventType.WALLET_CHANGE,
  payload: {
    address?: string,
    chainId?: number
  }
}
```

#### Error Events

```typescript
// All error events
{
  type: WalletConnectorEventType.ERROR_*,
  payload: {
    error: Error,
    message: string
  }
}
```

---

## Complete Usage Example

```typescript
import {
  initialize,
  WalletManager,
  WalletSelector,
  WalletEventListener,
  WalletType,
  ChainType,
  WalletConnectorEventType
} from '@jhseong7/wallet-connector';

// 1. Initialize library
initialize({
  appName: 'My DApp',
  jsonRpcUrl: 'https://mainnet.infura.io/v3/YOUR_KEY',
  chainId: 1
});

// 2. Initialize WalletManager
WalletManager.initialize({
  targetChainId: 1,
  walletAutoConnect: true,
  autoDisconnectOnChainMismatch: true
});

// 3. Setup event listeners
WalletEventListener.addEventListener('app', (eventType, payload) => {
  console.log('Event:', eventType, payload);
});

// 4. Connect wallet
async function connectMetamask() {
  try {
    const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
    await metamask.activate();
    WalletManager.getInstance().setWalletConnector(metamask);

    console.log('Connected:', metamask.currentAddress);
  } catch (error) {
    console.error('Connection failed:', error);
  }
}

// 5. Send transaction
async function sendEth(to: string, amount: string) {
  const connector = WalletManager.getInstance().walletConnector;
  if (!connector) return;

  const result = await connector.sendTransaction({
    to,
    value: amount,
    gas: 21000
  });

  console.log('TX hash:', result.transactionHash);
}

// 6. Interact with contract
async function transferTokens(tokenAddress: string, to: string, amount: string) {
  const connector = WalletManager.getInstance().walletConnector;
  if (!connector) return;

  const contract = connector.encodeContract(ERC20_ABI, tokenAddress);

  const result = await contract.methods.transfer(to, amount).send({
    from: connector.currentAddress
  });

  console.log('Transfer complete:', result.transactionHash);
}

// 7. Disconnect
function disconnect() {
  WalletManager.getInstance().disconnectWallet();
}
```

---

**Next**: [Integration Guide](./04-integration-guide.md)
