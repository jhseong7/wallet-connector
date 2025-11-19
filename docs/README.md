# Wallet Connector Library Documentation

> **Comprehensive documentation for `@jhseong7/wallet-connector`** - A multi-chain wallet abstraction library for Web3 applications.

## 📚 Documentation Index

### Core Documentation

1. **[Architecture Overview](./01-architecture-overview.md)**
   - Design philosophy and principles
   - High-level architecture
   - Layer organization
   - Module structure
   - Core principles
   - **Start here** if you want to understand the overall design

2. **[Component Guide](./02-component-guide.md)**
   - Detailed breakdown of each component
   - WalletManager, WalletSelector, WalletEventListener
   - Connector implementations
   - Contract encoders
   - Configuration system
   - **Read this** for deep component understanding

3. **[API Reference](./03-api-reference.md)**
   - Complete API documentation
   - Method signatures and parameters
   - Return types and interfaces
   - Usage examples for every API
   - **Use this** as your development reference

4. **[Integration Guide](./04-integration-guide.md)**
   - Installation instructions
   - Quick start guide
   - Framework integration (React, Vue, MobX)
   - Common patterns and recipes
   - Best practices
   - **Follow this** to integrate the library

5. **[Design Patterns](./05-design-patterns.md)**
   - Detailed explanation of patterns used
   - Singleton, Factory, Strategy, Observer, etc.
   - Why each pattern was chosen
   - Implementation details with diagrams
   - **Read this** to understand architectural decisions

6. **[Flow Diagrams](./06-flow-diagrams.md)**
   - Visual sequence diagrams
   - Connection flows
   - Transaction flows
   - Event propagation
   - Error handling
   - **Reference this** to understand operation flows

---

## 🚀 Quick Start

### Installation

```bash
npm install @jhseong7/wallet-connector web3 caver-js
```

### Basic Usage

```typescript
import {
  initialize,
  WalletManager,
  WalletSelector,
  WalletType
} from '@jhseong7/wallet-connector';

// 1. Initialize
initialize({
  appName: 'My DApp',
  chainId: 1
});

// 2. Setup manager
WalletManager.initialize({
  targetChainId: 1,
  walletAutoConnect: true
});

// 3. Connect wallet
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
await metamask.activate();
WalletManager.getInstance().setWalletConnector(metamask);
```

**👉 For complete integration guide, see [Integration Guide](./04-integration-guide.md)**

---

## 📖 Documentation Overview

### What is Wallet Connector?

Wallet Connector is a **TypeScript library** that provides a **unified interface** for interacting with multiple blockchain wallets across different chains. It abstracts away the complexity of dealing with different wallet APIs (Metamask, Kaikas, Klip, Coinbase, WalletConnect, etc.) and provides a consistent, type-safe way to:

- ✅ Connect to wallets
- ✅ Sign messages and transactions
- ✅ Interact with smart contracts
- ✅ Handle wallet events
- ✅ Manage wallet state
- ✅ Support multiple chains

### Key Features

```
┌────────────────────────────────────────────────────┐
│  🔌 Multi-Wallet Support                           │
│     • 10+ wallet integrations                      │
│     • Metamask, Kaikas, Klip, Coinbase, and more   │
│     • Easy to add new wallets                      │
└────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────┐
│  ⛓️ Multi-Chain Support                            │
│     • Ethereum, Klaytn, Polygon, Arbitrum, etc.    │
│     • Chain-specific optimizations                 │
│     • Automatic chain detection                    │
└────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────┐
│  🎯 Unified Interface                              │
│     • Same API regardless of wallet or chain       │
│     • IWalletConnector interface                   │
│     • Predictable behavior                         │
└────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────┐
│  🔄 Auto-Reconnect                                 │
│     • Session-based persistence                    │
│     • Automatic wallet restoration on reload       │
│     • Configurable expiry                          │
└────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────┐
│  📡 Event-Driven                                   │
│     • 14 event types                               │
│     • Publisher-subscriber pattern                 │
│     • Filtered event listeners                     │
└────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────┐
│  🛡️ Type-Safe                                      │
│     • Full TypeScript support                      │
│     • Strong typing throughout                     │
│     • IDE autocomplete                             │
└────────────────────────────────────────────────────┘
```

### Architecture at a Glance

```
┌─────────────────────────────────────────────────────┐
│                 Your Application                    │
└──────────────────────┬──────────────────────────────┘
                       │ Simple, unified API
                       ▼
┌─────────────────────────────────────────────────────┐
│               Wallet Connector Library              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐  │
│  │WalletManager │  │WalletSelector│  │  Events  │  │
│  │  (Facade)    │  │   (Factory)  │  │  (Pub/Sub│  │
│  └──────────────┘  └──────────────┘  └──────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │        Connector Implementations             │  │
│  │  Metamask │ Kaikas │ Klip │ Coinbase │ ...   │  │
│  └──────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────┘
                       │ Wallet-specific APIs
                       ▼
┌─────────────────────────────────────────────────────┐
│              Wallet Providers                       │
│  window.ethereum │ window.klaytn │ REST APIs │ SDKs│
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
               🌐 Blockchain Networks
```

**👉 For detailed architecture, see [Architecture Overview](./01-architecture-overview.md)**

---

## 🎯 Use Cases

### 1. DApp Wallet Integration

```typescript
// Support multiple wallets in your DApp
const wallets = WalletSelector.getByChainType(ChainType.ETHEREUM);
// Returns: [METAMASK, COINBASE, DCENT_ETHEREUM, WALLET_CONNECT]

wallets.forEach(type => {
  // Display wallet options in UI
  const connector = WalletSelector.getByWalletType(type);
  await connector.activate();
});
```

### 2. Multi-Chain Applications

```typescript
// Switch between chains easily
WalletManager.initialize({
  targetChainId: 1  // Ethereum
});

// Later...
WalletManager.initialize({
  targetChainId: 8217  // Klaytn
});
```

### 3. React Integration

```typescript
function WalletButton() {
  const { isConnected, address, connect, disconnect } = useWallet();

  if (isConnected) {
    return (
      <div>
        <span>{address}</span>
        <button onClick={disconnect}>Disconnect</button>
      </div>
    );
  }

  return <button onClick={() => connect(WalletType.METAMASK)}>Connect</button>;
}
```

**👉 For more examples, see [Integration Guide](./04-integration-guide.md)**

---

## 📊 Library Statistics

```
Total Lines of Code:  ~1,368 lines (TypeScript)
Supported Wallets:    10+
Supported Chains:     5
Event Types:          14
Design Patterns:      9+
Dependencies:         web3, caver-js
Build Output:         CJS + ESM
Type Declarations:    ✓ Included
```

---

## 🏗️ Key Design Patterns

The library employs mature software engineering patterns:

| Pattern | Purpose | Location |
|---------|---------|----------|
| **Singleton** | Single source of truth | WalletManager, Connectors |
| **Factory** | Create wallet instances | WalletSelector |
| **Strategy** | Interchangeable wallet algorithms | IWalletConnector |
| **Observer** | Event-driven communication | WalletEventListener |
| **Template Method** | Reusable base implementations | Base connectors |
| **Adapter** | Web3/Caver compatibility | Contract encoders |
| **Facade** | Simplified API | WalletManager |
| **Interface Segregation** | Focused capabilities | QR, DeepLink, Extension |
| **State Machine** | Connection lifecycle | WalletManager states |

**👉 For pattern details, see [Design Patterns](./05-design-patterns.md)**

---

## 🔍 Supported Wallets

### Ethereum-Compatible

| Wallet | Type | Platforms | Features |
|--------|------|-----------|----------|
| **Metamask** | Extension | Desktop, Mobile | ✓ Extension, ✓ Deep Link |
| **Coinbase Wallet** | SDK | Desktop, Mobile | ✓ SDK Integration |
| **D'CENT (ETH)** | Extension | Desktop | ✓ Hardware Wallet |
| **WalletConnect** | Protocol | Mobile | ✓ QR Code, ✓ Multi-wallet |

### Klaytn-Compatible

| Wallet | Type | Platforms | Features |
|--------|------|-----------|----------|
| **Kaikas** | Extension | Desktop | ✓ Extension |
| **Kaikas Mobile** | Mobile | Mobile | ✓ Deep Link |
| **Klip** | Server-based | Mobile | ✓ QR Code, ✓ Deep Link |
| **D'CENT (Klaytn)** | Extension | Desktop | ✓ Hardware Wallet |

### Supported Chains

- **Ethereum** (Chain ID: 1)
- **Klaytn** (Chain ID: 8217)
- **Polygon** (Chain ID: 137)
- **Arbitrum** (Chain ID: 42161)
- **Optimism** (Chain ID: 10)

---

## 📚 Documentation Structure

```
docs/
├── README.md                      ← You are here
├── 01-architecture-overview.md    ← Design & philosophy
├── 02-component-guide.md          ← Component deep-dive
├── 03-api-reference.md            ← API documentation
├── 04-integration-guide.md        ← How to integrate
├── 05-design-patterns.md          ← Pattern explanations
└── 06-flow-diagrams.md            ← Sequence diagrams
```

---

## 🎓 Learning Path

### For New Users

1. Read [Quick Start](#quick-start) above
2. Follow [Integration Guide](./04-integration-guide.md) - Quick Start section
3. Review [API Reference](./03-api-reference.md) - Basic APIs
4. Implement wallet connection in your app

### For Intermediate Users

1. Study [Component Guide](./02-component-guide.md)
2. Review [Integration Guide](./04-integration-guide.md) - Framework Integration
3. Understand [Flow Diagrams](./06-flow-diagrams.md)
4. Implement advanced features (auto-reconnect, events)

### For Advanced Users / Contributors

1. Study [Architecture Overview](./01-architecture-overview.md)
2. Analyze [Design Patterns](./05-design-patterns.md)
3. Review source code with documentation as reference
4. Understand rationale behind architectural decisions

---

## 🔧 Development Workflow

### Adding a New Wallet

1. **Create connector class** implementing `IWalletConnector`
2. **Add enum value** to `WalletType`
3. **Update WalletSelector** factory method
4. **Update walletmap.ts** with chain compatibility
5. **Add tests** for new connector
6. **Update documentation**

**Example structure:**
```typescript
class NewWalletConnector implements IWalletConnector {
  private static instance: NewWalletConnector;

  public static create(): NewWalletConnector {
    if (!NewWalletConnector.instance) {
      NewWalletConnector.instance = new NewWalletConnector();
    }
    return NewWalletConnector.instance;
  }

  async activate(): Promise<void> {
    // Implementation
  }

  // ... other required methods
}
```

**👉 See [Architecture Overview](./01-architecture-overview.md) for details**

---

## 📖 Common Scenarios

### Scenario 1: Basic Wallet Connection

```typescript
// 1. Initialize
initialize({ appName: 'My DApp', chainId: 1 });
WalletManager.initialize({ targetChainId: 1 });

// 2. Connect
const connector = WalletSelector.getByWalletType(WalletType.METAMASK);
await connector.activate();
WalletManager.getInstance().setWalletConnector(connector);

// 3. Use
const balance = await connector.getBalance();
```

### Scenario 2: Event Handling

```typescript
WalletEventListener.addEventListener('app', (eventType, payload) => {
  switch (eventType) {
    case WalletConnectorEventType.WALLET_CONNECT:
      console.log('Connected!');
      break;
    case WalletConnectorEventType.WALLET_CHANGE_ADDRESS:
      console.log('Address changed:', payload.address);
      break;
  }
});
```

### Scenario 3: Contract Interaction

```typescript
const connector = WalletManager.getInstance().walletConnector;
const contract = connector.encodeContract(ERC20_ABI, tokenAddress);

// Read
const balance = await contract.methods.balanceOf(userAddress).call();

// Write
const tx = await contract.methods.transfer(to, amount).send({
  from: connector.currentAddress
});
```

**👉 For more scenarios, see [Integration Guide](./04-integration-guide.md)**

---

## 🤝 Contributing

### Documentation Contributions

We welcome improvements to documentation! To contribute:

1. **Fork** the repository
2. **Edit** documentation files (Markdown + Mermaid)
3. **Test** that Mermaid diagrams render correctly
4. **Submit** a pull request

### Code Contributions

1. Review [Architecture Overview](./01-architecture-overview.md)
2. Understand [Design Patterns](./05-design-patterns.md)
3. Follow existing patterns and conventions
4. Add tests and documentation
5. Submit pull request

---

## 📝 License

This library is open source. Check the main repository for license information.

---

## 🔗 Resources

### External Links

- **Web3.js Documentation**: https://web3js.readthedocs.io/
- **Caver.js Documentation**: https://docs.klaytn.foundation/content/dapp/sdk/caver-js
- **ERC-1193 Standard**: https://eips.ethereum.org/EIPS/eip-1193
- **EIP-712 (Typed Data)**: https://eips.ethereum.org/EIPS/eip-712

### Internal Documentation

- [Architecture Overview](./01-architecture-overview.md) - Start here for design philosophy
- [Component Guide](./02-component-guide.md) - Deep dive into components
- [API Reference](./03-api-reference.md) - Complete API docs
- [Integration Guide](./04-integration-guide.md) - How to use the library
- [Design Patterns](./05-design-patterns.md) - Architectural patterns
- [Flow Diagrams](./06-flow-diagrams.md) - Visual operation flows

---

## 💡 Tips and Tricks

### Debugging

```typescript
// Enable detailed logging
WalletEventListener.addEventListener('debug', (type, payload) => {
  console.log('[Wallet Event]', type, payload);
});
```

### Type Safety

```typescript
// Use type guards for connector capabilities
import type { IQRConnector } from '@jhseong7/wallet-connector';

function supportsQR(connector: IWalletConnector): connector is IQRConnector {
  return 'qrCode' in connector;
}

if (supportsQR(connector)) {
  // TypeScript knows connector has QR methods
  connector.setQrCodeSetCallback((qr) => displayQR(qr));
}
```

### Performance

```typescript
// Connectors are singletons - reuse them
const metamask = WalletSelector.getByWalletType(WalletType.METAMASK);
// Subsequent calls return the same instance
```

---

## 📞 Support

For questions, issues, or suggestions:

1. **Check documentation** - Most questions are answered here
2. **Review examples** in [Integration Guide](./04-integration-guide.md)
3. **Check flow diagrams** in [Flow Diagrams](./06-flow-diagrams.md)
4. **Open an issue** on GitHub
5. **Submit a PR** if you can fix it yourself

---

## 🎉 Acknowledgments

This library builds on top of excellent open-source projects:

- **Web3.js** - Ethereum JavaScript API
- **Caver.js** - Klaytn JavaScript API
- **Coinbase Wallet SDK** - Coinbase integration
- **WalletConnect** - Multi-wallet protocol

Special thanks to all contributors and the Web3 community!

---

**Happy Coding! 🚀**

*For detailed technical documentation, explore the individual documentation files linked above.*
