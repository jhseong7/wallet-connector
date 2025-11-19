# Flow Diagrams

## Table of Contents
- [Library Initialization](#library-initialization)
- [Wallet Connection Flow](#wallet-connection-flow)
- [Auto-Reconnect Flow](#auto-reconnect-flow)
- [Transaction Flow](#transaction-flow)
- [Contract Interaction Flow](#contract-interaction-flow)
- [Event Propagation Flow](#event-propagation-flow)
- [QR Code Wallet Flow](#qr-code-wallet-flow)
- [Chain Mismatch Handling](#chain-mismatch-handling)
- [Error Handling Flow](#error-handling-flow)

---

## Library Initialization

### Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Application
    participant Init as initialize()
    participant Cfg as Config
    participant WM as WalletManager
    participant WE as WalletEventListener

    App->>Init: initialize(options)
    activate Init

    Init->>Cfg: Config.initialize(options)
    activate Cfg
    Cfg->>Cfg: Store baseUrl, appName, etc.
    Cfg-->>Init: ✓
    deactivate Cfg

    Init-->>App: ✓
    deactivate Init

    App->>WM: WalletManager.initialize(options)
    activate WM
    WM->>WM: Create instance if not exists
    WM->>WM: Set options (targetChainId, etc.)

    alt walletAutoConnect = true
        WM->>WM: restoreWalletState()
        Note over WM: Auto-reconnect if session exists
    end

    WM-->>App: WalletManager instance
    deactivate WM

    App->>WE: WalletEventListener.addEventListener()
    activate WE
    WE->>WE: Register event listener
    WE-->>App: ✓
    deactivate WE

    Note over App: Library ready to use
```

### ASCII Flow

```
┌──────────────┐
│ Application  │
└──────┬───────┘
       │
       │ 1. initialize(options)
       ▼
┌──────────────────────────────┐
│ Config.initialize()          │
│ • Store baseUrl              │
│ • Store appName              │
│ • Store jsonRpcUrl           │
│ • Store chainId              │
└──────┬───────────────────────┘
       │
       │ 2. WalletManager.initialize()
       ▼
┌──────────────────────────────┐
│ WalletManager                │
│ • Create singleton           │
│ • Set targetChainId          │
│ • Set walletAutoConnect      │
│ • Set autoDisconnect...      │
└──────┬───────────────────────┘
       │
       │ 3. If walletAutoConnect
       ▼
┌──────────────────────────────┐
│ restoreWalletState()         │
│ • Check session storage      │
│ • Restore if valid           │
│ • Emit AUTO_CONNECTED event  │
└──────┬───────────────────────┘
       │
       │ 4. Setup event listeners
       ▼
┌──────────────────────────────┐
│ WalletEventListener          │
│ • Register app listeners     │
└──────┬───────────────────────┘
       │
       ▼
   Ready!
```

---

## Wallet Connection Flow

### Extension Wallet (Metamask, Kaikas)

```mermaid
sequenceDiagram
    participant App as Application
    participant WS as WalletSelector
    participant MM as MetamaskConnector
    participant Prov as window.ethereum
    participant WM as WalletManager
    participant WE as WalletEventListener

    App->>WS: getByWalletType(METAMASK)
    activate WS
    WS->>MM: MetamaskConnector.create()
    activate MM
    MM-->>WS: connector instance
    deactivate MM
    WS-->>App: connector
    deactivate WS

    App->>MM: activate()
    activate MM

    MM->>MM: Check hasExtension()
    alt Extension not found
        MM-->>App: throw ERROR_PROVIDER_NOT_FOUND
    end

    MM->>MM: initProvider()
    MM->>Prov: request({ method: 'eth_requestAccounts' })
    activate Prov

    Note over Prov: User approves in Metamask popup

    alt User approves
        Prov-->>MM: [accounts]
        MM->>MM: Set currentAddress = accounts[0]
        MM->>MM: Get chainId
        MM->>MM: setupEventListeners()
        MM-->>App: ✓ Connected
    else User rejects
        Prov-->>MM: Error (code: 4001)
        MM->>WE: dispatchEvent(ERROR_USER_DENIED)
        MM-->>App: throw Error
    end

    deactivate Prov
    deactivate MM

    App->>WM: setWalletConnector(connector)
    activate WM
    WM->>WM: Disconnect previous wallet if any
    WM->>WM: Set _walletConnector = connector
    WM->>WM: Register callbacks
    WM->>WM: Save to session storage
    WM->>WE: dispatchEvent(WALLET_CONNECT)
    WM-->>App: ✓
    deactivate WM

    Note over App: Wallet connected and ready
```

### ASCII Flow

```
User clicks "Connect Metamask"
         │
         ▼
┌────────────────────────┐
│ WalletSelector         │
│ .getByWalletType()     │
└─────────┬──────────────┘
          │
          │ Returns MetamaskConnector instance
          ▼
┌────────────────────────┐
│ MetamaskConnector      │
│ .activate()            │
└─────────┬──────────────┘
          │
          │ 1. Check extension exists
          ▼
     ┌─────────┐
     │Provider?│
     └────┬────┘
          │
    ┌─────┴─────┐
    │YES        │NO
    ▼           ▼
Continue    Throw Error
    │       (Install Metamask)
    │
    │ 2. Request accounts
    ▼
┌──────────────────────┐
│ window.ethereum      │
│ .request()           │
└─────────┬────────────┘
          │
    ┌─────┴─────┐
    │  Metamask │
    │  Popup    │
    └─────┬─────┘
          │
    ┌─────┴──────┐
    │Approve│Deny│
    ▼           ▼
┌────────┐  ┌───────┐
│Get     │  │Throw  │
│accounts│  │Error  │
└───┬────┘  └───────┘
    │
    │ 3. Setup state
    ▼
┌────────────────────────┐
│ Set currentAddress     │
│ Set chainId            │
│ Setup event listeners  │
└─────────┬──────────────┘
          │
          │ 4. Register with manager
          ▼
┌────────────────────────┐
│ WalletManager          │
│ .setWalletConnector()  │
└─────────┬──────────────┘
          │
          │ 5. Emit event
          ▼
┌────────────────────────┐
│ WalletEventListener    │
│ WALLET_CONNECT event   │
└────────────────────────┘
```

---

## Auto-Reconnect Flow

### On Page Reload

```mermaid
sequenceDiagram
    participant Browser as Browser
    participant WM as WalletManager
    participant SS as SessionStorage
    participant WS as WalletSelector
    participant Conn as Connector
    participant Prov as Provider
    participant WE as WalletEventListener

    Browser->>WM: new WalletManager()
    activate WM

    alt walletAutoConnect = true
        WM->>WM: restoreWalletState()
        activate WM

        WM->>SS: getItem('wallet-state')
        activate SS
        SS-->>WM: { walletType, address, chainId, expiry }
        deactivate SS

        alt Session exists and not expired
            WM->>WS: getByWalletType(walletType)
            activate WS
            WS-->>WM: connector
            deactivate WS

            WM->>Conn: restoreState(address, chainId)
            activate Conn

            Conn->>Conn: Check provider exists
            Conn->>Prov: Check current accounts
            activate Prov
            Prov-->>Conn: [current accounts]
            deactivate Prov

            alt Address matches AND chain matches
                Conn->>Conn: isUnlocked()
                alt Wallet is unlocked
                    Conn->>Conn: Set state
                    Conn->>Conn: Setup listeners
                    Conn-->>WM: ✓ Restored
                    WM->>WM: setWalletConnector(connector)
                    WM->>WE: dispatchEvent(WALLET_AUTO_CONNECTED)
                else Wallet is locked
                    Conn-->>WM: ✗ Failed (locked)
                    WM->>SS: removeItem('wallet-state')
                    WM->>WE: dispatchEvent(ERROR_UNLOCK_REQUIRED)
                end
            else State mismatch
                Conn-->>WM: ✗ Failed (mismatch)
                WM->>SS: removeItem('wallet-state')
            end

            deactivate Conn
        else Session expired or not found
            Note over WM: No auto-reconnect
        end

        deactivate WM
    end

    deactivate WM
```

### ASCII Flow

```
Page Reload
    │
    ▼
┌─────────────────────┐
│ WalletManager       │
│ constructor()       │
└──────┬──────────────┘
       │
       │ Is walletAutoConnect enabled?
       ▼
   ┌───────┐
   │ YES?  │
   └───┬───┘
       │
       │ restoreWalletState()
       ▼
┌─────────────────────┐
│ SessionStorage      │
│ Check saved state   │
└──────┬──────────────┘
       │
   ┌───┴────┐
   │ Found? │
   └───┬────┘
       │
  ┌────┴─────┐
  │YES       │NO
  ▼          ▼
State      Skip
Found      Auto-connect
  │
  │ Check expiry
  ▼
┌───────────┐
│ Expired?  │
└─────┬─────┘
      │
 ┌────┴────┐
 │NO      │YES
 ▼         ▼
Valid    Clear
State    State
 │
 │ Get connector
 ▼
┌──────────────────────┐
│ WalletSelector       │
│ .getByWalletType()   │
└──────┬───────────────┘
       │
       │ Restore state
       ▼
┌──────────────────────┐
│ connector            │
│ .restoreState()      │
└──────┬───────────────┘
       │
       │ Check provider state
       ▼
┌─────────────────────────┐
│ • Same address?         │
│ • Same chain?           │
│ • Wallet unlocked?      │
└──────┬──────────────────┘
       │
   ┌───┴────┐
   │All OK? │
   └───┬────┘
       │
  ┌────┴────┐
  │YES     │NO
  ▼         ▼
┌─────┐  ┌──────┐
│Auto │  │Clear │
│conn │  │state │
│ected│  │      │
└─────┘  └──────┘
  │
  │ Emit event
  ▼
┌────────────────────────┐
│ WALLET_AUTO_CONNECTED  │
└────────────────────────┘
```

---

## Transaction Flow

### Simple Value Transfer

```mermaid
sequenceDiagram
    participant App as Application
    participant Conn as Connector
    participant Prov as Provider
    participant BC as Blockchain

    App->>Conn: sendTransaction({ to, value, gas })
    activate Conn

    Conn->>Conn: Validate transaction data
    Conn->>Conn: Build transaction object

    Conn->>Prov: sendTransaction(txObj)
    activate Prov

    Note over Prov: User confirms in wallet

    Prov->>BC: Broadcast transaction
    activate BC

    Prov-->>Conn: transactionHash

    Note over Conn: Wait for receipt

    loop Poll for receipt
        Conn->>Prov: getTransactionReceipt(hash)
        Prov-->>Conn: receipt or null
    end

    BC-->>Prov: Transaction mined
    deactivate BC

    Prov-->>Conn: receipt
    deactivate Prov

    Conn->>Conn: Format result
    Conn-->>App: { transactionHash, receipt }
    deactivate Conn
```

### Contract Method Call

```mermaid
sequenceDiagram
    participant App as Application
    participant Conn as Connector
    participant Enc as ContractEncoder
    participant Contract as Contract Instance
    participant Prov as Provider
    participant BC as Blockchain

    App->>Conn: encodeContract(abi, address)
    activate Conn

    Conn->>Enc: new ContractEncoder(web3/caver)
    activate Enc

    Enc->>Enc: Convert ABI to library format
    Enc->>Enc: Create contract instance

    Enc-->>Conn: IContract
    deactivate Enc

    Conn-->>App: contract
    deactivate Conn

    App->>Contract: methods.transfer(to, amount)
    activate Contract
    Contract-->>App: IContractMethod
    deactivate Contract

    App->>Contract: .send({ from, gas })
    activate Contract

    Contract->>Contract: Encode function call
    Contract->>Prov: sendTransaction({ to, data, from, gas })
    activate Prov

    Note over Prov: User confirms

    Prov->>BC: Broadcast transaction
    activate BC

    Prov-->>Contract: transactionHash

    loop Wait for confirmation
        Contract->>Prov: getTransactionReceipt(hash)
        Prov-->>Contract: receipt or null
    end

    BC-->>Prov: Transaction mined
    deactivate BC

    Prov-->>Contract: receipt
    deactivate Prov

    Contract->>Contract: Parse receipt
    Contract-->>App: { transactionHash, receipt }
    deactivate Contract
```

### ASCII Flow

```
Application initiates transaction
           │
           ▼
┌──────────────────────────┐
│ connector.sendTransaction│
│ ({ to, value, gas })     │
└──────────┬───────────────┘
           │
           │ 1. Validate params
           ▼
┌──────────────────────────┐
│ • Check 'to' address     │
│ • Validate 'value'       │
│ • Set default gas        │
└──────────┬───────────────┘
           │
           │ 2. Build transaction
           ▼
┌──────────────────────────┐
│ txObject = {             │
│   from: currentAddress,  │
│   to: '0x...',          │
│   value: '1000...',     │
│   gas: 21000            │
│ }                        │
└──────────┬───────────────┘
           │
           │ 3. Send to provider
           ▼
┌──────────────────────────┐
│ provider.sendTransaction │
└──────────┬───────────────┘
           │
           ▼
     ┌──────────┐
     │  Wallet  │
     │  Popup   │
     └────┬─────┘
          │
    ┌─────┴──────┐
    │Confirm│Deny│
    ▼            ▼
 Continue     Throw Error
    │         (User denied)
    │
    │ 4. Get TX hash
    ▼
┌──────────────────────────┐
│ transactionHash:         │
│ '0xabc123...'           │
└──────────┬───────────────┘
           │
           │ 5. Wait for receipt
           ▼
┌──────────────────────────┐
│ Poll every 1s:           │
│ getTransactionReceipt()  │
└──────────┬───────────────┘
           │
     ┌─────┴─────┐
     │ Receipt?  │
     └─────┬─────┘
           │
      ┌────┴────┐
      │NO      │YES
      ▼         ▼
   Continue   Got
   Polling    Receipt
              │
              │ 6. Return result
              ▼
┌──────────────────────────┐
│ {                        │
│   transactionHash,       │
│   receipt: {             │
│     blockNumber,         │
│     gasUsed,            │
│     status: true        │
│   }                      │
│ }                        │
└──────────────────────────┘
```

---

## Contract Interaction Flow

### Full Contract Call Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Conn as Connector (Ethereum)
    participant W3Enc as Web3ContractEncoder
    participant W3 as Web3
    participant W3Contract as Web3 Contract
    participant Prov as window.ethereum

    Note over App: User wants to call contract method

    App->>Conn: encodeContract(abi, contractAddress)
    activate Conn

    Conn->>W3Enc: new Web3ContractEncoder(web3)
    activate W3Enc

    W3Enc->>W3Enc: convertABI(abi) → Web3 format
    W3Enc->>W3: new web3.eth.Contract(web3Abi, address)
    activate W3

    W3->>W3Contract: Create contract instance
    W3-->>W3Enc: web3Contract
    deactivate W3

    W3Enc->>W3Enc: wrapContract(web3Contract)
    Note over W3Enc: Wrap to match IContract interface

    W3Enc-->>Conn: IContract
    deactivate W3Enc

    Conn-->>App: contract
    deactivate Conn

    Note over App: Access contract method

    App->>W3Contract: contract.methods.balanceOf(address)
    activate W3Contract
    W3Contract-->>App: ContractMethod
    deactivate W3Contract

    Note over App: Execute read operation

    App->>W3Contract: method.call()
    activate W3Contract

    W3Contract->>Prov: eth_call (read-only)
    activate Prov
    Prov-->>W3Contract: result (no gas cost)
    deactivate Prov

    W3Contract-->>App: balance (string)
    deactivate W3Contract

    Note over App: Execute write operation

    App->>W3Contract: contract.methods.transfer(to, amount)
    activate W3Contract
    W3Contract-->>App: ContractMethod
    deactivate W3Contract

    App->>W3Contract: method.send({ from, gas })
    activate W3Contract

    W3Contract->>W3Contract: Encode function data
    W3Contract->>Prov: eth_sendTransaction
    activate Prov

    Note over Prov: User confirms transaction

    Prov-->>W3Contract: transactionHash
    Note over W3Contract: Wait for receipt...

    Prov-->>W3Contract: receipt
    deactivate Prov

    W3Contract-->>App: { transactionHash, receipt }
    deactivate W3Contract
```

---

## Event Propagation Flow

### Address Change Event

```mermaid
sequenceDiagram
    participant Prov as window.ethereum
    participant Conn as MetamaskConnector
    participant WM as WalletManager
    participant WE as WalletEventListener
    participant UI as UI Component
    participant Analytics as Analytics

    Note over Prov: User switches account in Metamask

    Prov->>Conn: accountsChanged event
    activate Conn

    Conn->>Conn: handleAccountsChanged(accounts)
    Conn->>Conn: prevAddress = currentAddress
    Conn->>Conn: currentAddress = accounts[0]

    Conn->>WM: onAddressChangeCallback(new, prev)
    activate WM

    WM->>WM: Update internal state
    WM->>WM: Save to session storage
    WM->>WM: Trigger registered callbacks

    WM->>WE: dispatchEvent(WALLET_CHANGE_ADDRESS)
    activate WE

    WE->>WE: Find all listeners

    par Parallel notification
        WE->>UI: callback(WALLET_CHANGE_ADDRESS, payload)
        activate UI
        UI->>UI: Update displayed address
        UI-->>WE: ✓
        deactivate UI
    and
        WE->>Analytics: callback(WALLET_CHANGE_ADDRESS, payload)
        activate Analytics
        Analytics->>Analytics: Log event
        Analytics-->>WE: ✓
        deactivate Analytics
    end

    WE-->>WM: ✓
    deactivate WE

    WM-->>Conn: ✓
    deactivate WM

    Conn-->>Prov: ✓
    deactivate Conn
```

### ASCII Flow

```
User switches account in Metamask
            │
            ▼
┌───────────────────────┐
│ window.ethereum       │
│ emits: accountsChanged│
└───────────┬───────────┘
            │
            │ Event propagates
            ▼
┌───────────────────────┐
│ MetamaskConnector     │
│ .handleAccountsChanged│
└───────────┬───────────┘
            │
            │ 1. Update state
            ▼
┌───────────────────────┐
│ prevAddress = current │
│ currentAddress = new  │
└───────────┬───────────┘
            │
            │ 2. Notify manager
            ▼
┌───────────────────────┐
│ WalletManager         │
│ .onAddressChange()    │
└───────────┬───────────┘
            │
            ├── Save to SessionStorage
            │
            ├── Trigger registered callbacks
            │
            │ 3. Dispatch event
            ▼
┌───────────────────────┐
│ WalletEventListener   │
│ .dispatchEvent()      │
└───────────┬───────────┘
            │
            │ Find all listeners
            │
     ┌──────┴──────┬──────────┬────────┐
     │             │          │        │
     ▼             ▼          ▼        ▼
┌─────────┐  ┌──────────┐ ┌──────┐  ...
│UI Comp  │  │Analytics │ │Store │
│Update   │  │Log event │ │Update│
│address  │  │          │ │      │
└─────────┘  └──────────┘ └──────┘
```

---

## QR Code Wallet Flow

### Klip Connector Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Klip as KlipConnector
    participant API as Klip API
    participant QR as QR Display
    participant User as User's Phone

    App->>Klip: activate()
    activate Klip

    Klip->>Klip: setQrCodeSetCallback(displayQR)

    Klip->>API: POST /prepare (auth request)
    activate API
    API-->>Klip: { request_key, expiration_time }
    deactivate API

    Klip->>Klip: Generate QR code from request_key
    Klip->>Klip: Generate deeplink

    Klip->>QR: callback(qrCode, deeplink)
    activate QR
    QR->>QR: Display QR code
    QR->>QR: Show deeplink button
    QR-->>Klip: ✓
    deactivate QR

    Klip->>Klip: startPolling(request_key)

    Note over Klip,User: User scans QR or clicks deeplink

    User->>API: Scan QR / Open deeplink
    User->>API: Approve in Klip app

    loop Poll every 1 second (max 300s)
        Klip->>API: GET /result?request_key=xxx
        activate API

        alt Request not completed
            API-->>Klip: { status: 'prepared' }
            Note over Klip: Continue polling
        else Request completed
            API-->>Klip: { status: 'completed', result: { klaytn_address } }
            Klip->>Klip: Stop polling
            Klip->>Klip: Set currentAddress
            Klip->>Klip: Set chainId
            Klip-->>App: ✓ Connected
        else Request canceled
            API-->>Klip: { status: 'canceled' }
            Klip->>Klip: Stop polling
            Klip-->>App: ✗ Error (User canceled)
        else Timeout (300s)
            Klip->>Klip: Stop polling
            Klip-->>App: ✗ Error (Timeout)
        end

        deactivate API
    end

    deactivate Klip
```

### ASCII Flow

```
User clicks "Connect Klip"
         │
         ▼
┌────────────────────────┐
│ KlipConnector.activate │
└─────────┬──────────────┘
          │
          │ 1. Request auth
          ▼
┌────────────────────────┐
│ POST /prepare          │
│ {                      │
│   type: 'auth',        │
│   callback: baseUrl    │
│ }                      │
└─────────┬──────────────┘
          │
          │ Response
          ▼
┌────────────────────────┐
│ {                      │
│   request_key: 'xxx',  │
│   expiration_time: ... │
│ }                      │
└─────────┬──────────────┘
          │
          │ 2. Generate QR & deeplink
          ▼
┌────────────────────────┐
│ QR Code:               │
│ ┌──────────────────┐   │
│ │▓▓░░▓▓░░▓▓░░▓▓░░│   │
│ │░░▓▓░░▓▓░░▓▓░░▓▓│   │
│ │▓▓░░▓▓░░▓▓░░▓▓░░│   │
│ └──────────────────┘   │
│                        │
│ Deeplink:              │
│ kakaotalk://klipwallet │
└─────────┬──────────────┘
          │
          │ Display to user
          │
          │ 3. Start polling
          ▼
┌────────────────────────┐
│ setInterval(1000ms)    │
│ GET /result?req=xxx    │
└─────────┬──────────────┘
          │
     ┌────┴────┐
     │ Every 1s│
     │ (max    │
     │ 300s)   │
     └────┬────┘
          │
          ▼
┌─────────────────────┐
│ Check status:       │
│                     │
│ • prepared    → Wait│
│ • completed   → Done│
│ • canceled    → Err │
│ • timeout     → Err │
└─────────┬───────────┘
          │
     ┌────┴────┐
     │completed│
     └────┬────┘
          │
          │ 4. Extract result
          ▼
┌────────────────────────┐
│ result: {              │
│   klaytn_address: ..., │
│   ...                  │
│ }                      │
└─────────┬──────────────┘
          │
          │ 5. Set state
          ▼
┌────────────────────────┐
│ currentAddress = ...   │
│ chainId = 8217         │
│ Stop polling           │
└─────────┬──────────────┘
          │
          ▼
    Connected!
```

---

## Chain Mismatch Handling

```mermaid
sequenceDiagram
    participant Prov as Provider
    participant Conn as Connector
    participant WM as WalletManager
    participant WE as WalletEventListener
    participant App as Application

    Note over WM: WalletManager configured with targetChainId = 1

    Note over Prov: User switches chain in wallet

    Prov->>Conn: chainChanged event (chainId: 5)
    activate Conn

    Conn->>Conn: Update chainId = 5

    Conn->>WM: onNetworkChangeCallback(5, 1)
    activate WM

    WM->>WM: checkTargetChain()

    alt autoDisconnectOnChainMismatch = true
        WM->>WM: Current chain (5) != target (1)

        WM->>WE: dispatchEvent(ERROR_WRONG_NETWORK)
        activate WE
        WE->>App: Event notification
        activate App
        App->>App: Show error: "Wrong network"
        App-->>WE: ✓
        deactivate App
        WE-->>WM: ✓
        deactivate WE

        WM->>WM: disconnectWallet()
        WM->>WM: Clear connector
        WM->>WM: Clear session storage

        WM->>WE: dispatchEvent(WALLET_DISCONNECT)
        activate WE
        WE->>App: Event notification
        activate App
        App->>App: Update UI (disconnected)
        App-->>WE: ✓
        deactivate App
        WE-->>WM: ✓
        deactivate WE

        WM-->>Conn: ✓
    else autoDisconnectOnChainMismatch = false
        WM->>WE: dispatchEvent(ERROR_WRONG_NETWORK)
        activate WE
        WE->>App: Event notification
        activate App
        App->>App: Show warning
        App-->>WE: ✓
        deactivate App
        WE-->>WM: ✓
        deactivate WE

        Note over WM: Keep connection, but notify error

        WM-->>Conn: ✓
    end

    deactivate WM
    deactivate Conn
```

---

## Error Handling Flow

### Provider Not Found

```mermaid
sequenceDiagram
    participant App as Application
    participant Conn as MetamaskConnector
    participant WE as WalletEventListener

    App->>Conn: activate()
    activate Conn

    Conn->>Conn: Check hasExtension()

    alt window.ethereum exists
        Note over Conn: Continue activation
    else window.ethereum not found
        Conn->>WE: dispatchEvent(ERROR_PROVIDER_NOT_FOUND)
        activate WE
        WE->>App: Event notification
        WE-->>Conn: ✓
        deactivate WE

        Conn-->>App: throw Error('Metamask not found')
    end

    deactivate Conn
```

### User Rejection

```mermaid
sequenceDiagram
    participant App as Application
    participant Conn as Connector
    participant Prov as Provider
    participant WE as WalletEventListener

    App->>Conn: activate()
    activate Conn

    Conn->>Prov: request({ method: 'eth_requestAccounts' })
    activate Prov

    Note over Prov: User clicks "Reject"

    Prov-->>Conn: Error { code: 4001, message: 'User rejected' }
    deactivate Prov

    Conn->>WE: dispatchEvent(ERROR_USER_DENIED)
    activate WE
    WE->>App: Event notification
    WE-->>Conn: ✓
    deactivate WE

    Conn-->>App: throw Error('User denied connection')
    deactivate Conn
```

### Transaction Failure

```mermaid
sequenceDiagram
    participant App as Application
    participant Conn as Connector
    participant Prov as Provider
    participant WE as WalletEventListener

    App->>Conn: sendTransaction(txData)
    activate Conn

    Conn->>Prov: sendTransaction(txObj)
    activate Prov

    alt Transaction succeeds
        Prov-->>Conn: { receipt, status: true }
        Conn-->>App: { transactionHash, receipt }
    else Transaction reverts
        Prov-->>Conn: { receipt, status: false }

        Conn->>WE: dispatchEvent(ERROR_TRANSACTION_FAILED)
        activate WE
        WE->>App: Event notification
        WE-->>Conn: ✓
        deactivate WE

        Conn-->>App: throw TransactionException('Transaction failed')
    else Insufficient gas
        Prov-->>Conn: Error { code: -32000, message: 'insufficient funds' }

        Conn->>WE: dispatchEvent(ERROR_TRANSACTION_FAILED)
        activate WE
        WE->>App: Event notification
        WE-->>Conn: ✓
        deactivate WE

        Conn-->>App: throw Error('Insufficient funds for gas')
    end

    deactivate Prov
    deactivate Conn
```

---

## Complete Application Flow

### Full User Journey

```
┌─────────────────────────────────────────────────┐
│  1. APPLICATION STARTUP                         │
└─────────────────────────────────────────────────┘
          │
          ├─ initialize({ appName, chainId, ... })
          ├─ WalletManager.initialize({ targetChainId, ... })
          └─ WalletEventListener.addEventListener(...)
          │
          ▼
┌─────────────────────────────────────────────────┐
│  2. AUTO-RECONNECT (if enabled)                 │
└─────────────────────────────────────────────────┘
          │
          ├─ Check session storage
          ├─ Restore wallet state if valid
          └─ Emit WALLET_AUTO_CONNECTED
          │
          ▼
┌─────────────────────────────────────────────────┐
│  3. USER INTERACTION                            │
└─────────────────────────────────────────────────┘
          │
     ┌────┴────┐
     │ Already │
     │connected│
     └────┬────┘
          │
    ┌─────┴──────┐
    │YES        │NO
    ▼            ▼
┌────────┐  ┌──────────┐
│Show    │  │Show      │
│address │  │"Connect  │
│        │  │Wallet"   │
└───┬────┘  └────┬─────┘
    │            │
    │            │ User clicks connect
    │            ▼
    │       ┌──────────────────┐
    │       │ Show wallet      │
    │       │ selection modal  │
    │       └────┬─────────────┘
    │            │
    │            │ User selects Metamask
    │            ▼
    │       ┌──────────────────┐
    │       │ WalletSelector   │
    │       │ .getByWalletType │
    │       └────┬─────────────┘
    │            │
    │            │ connector.activate()
    │            ▼
    │       ┌──────────────────┐
    │       │ Metamask popup   │
    │       │ (User approves)  │
    │       └────┬─────────────┘
    │            │
    │            │ WalletManager.setWalletConnector
    │            ▼
    │       ┌──────────────────┐
    │       │ WALLET_CONNECT   │
    │       │ event emitted    │
    │       └────┬─────────────┘
    │            │
    └────────────┴─ Connected state
                 │
                 ▼
┌─────────────────────────────────────────────────┐
│  4. WALLET OPERATIONS                           │
└─────────────────────────────────────────────────┘
          │
          ├─ Get balance
          ├─ Send transaction
          ├─ Sign message
          ├─ Interact with contracts
          │
          │ Events emitted as changes occur:
          ├─ WALLET_CHANGE_ADDRESS
          ├─ WALLET_CHANGE_CHAIN
          └─ ERROR_* events
          │
          ▼
┌─────────────────────────────────────────────────┐
│  5. DISCONNECTION                               │
└─────────────────────────────────────────────────┘
          │
          ├─ User clicks disconnect OR
          ├─ Chain mismatch detected OR
          └─ User closes page
          │
          ├─ WalletManager.disconnectWallet()
          ├─ Clear session storage
          └─ Emit WALLET_DISCONNECT
          │
          ▼
     Back to step 3
```

---

**Next**: [Main Documentation Index](./README.md)
