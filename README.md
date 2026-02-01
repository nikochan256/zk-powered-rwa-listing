# 🌐 RWA Marketplace Frontend — Zero-Knowledge Bridge Interface

A decentralized frontend application for browsing, listing, and trading **Real World Assets (RWA)** with **zero-knowledge bridge deployment** for cross-chain asset transfers.

Built with privacy-first architecture, enabling users to list RWAs, deploy ZK-proofs, and bridge assets across multiple blockchain networks without exposing sensitive data.

---

## ✨ Features

### 🏦 RWA Asset Marketplace
- **Browse RWA Listings** — Explore tokenized real-world assets
- **List New Assets** — Register RWAs with ZK-proof verification
- **Asset Details** — View comprehensive asset information
- **Search & Filter** — Find assets by category, price, location
- **Trading Interface** — Buy, sell, and transfer RWA tokens

### 🌉 ZK-Bridge Deployment
- **Cross-Chain Transfers** — Bridge assets between Stellar, Ethereum, Polygon
- **Zero-Knowledge Proofs** — Private asset transfers with public verification
- **Proof Generation** — Client-side ZK-proof creation
- **Bridge Monitoring** — Track cross-chain transaction status
- **Gas Optimization** — Estimate and optimize transaction costs

### 🔐 Privacy & Security
- **ZK Non-Membership Proofs** — Verify asset uniqueness without data exposure
- **Encrypted Metadata** — Protect sensitive asset information
- **Wallet Integration** — Freighter (Stellar), MetaMask, WalletConnect
- **Multi-Signature Support** — Enhanced security for high-value assets

---

## 🎯 User Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          USER INTERACTION FLOW                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────┐
│   User       │
│   Visits     │
│   Platform   │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│                    CONNECT WALLET                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Freighter  │  │  MetaMask   │  │WalletConnect│         │
│  │  (Stellar)  │  │ (Ethereum)  │  │  (Multi)    │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
└─────────┼─────────────────┼─────────────────┼───────────────┘
          └─────────────────┴─────────────────┘
                           │
          ┌────────────────┴────────────────┐
          │                                 │
          ▼                                 ▼
┌─────────────────────┐          ┌─────────────────────┐
│   BROWSE RWA        │          │   LIST NEW RWA      │
│   MARKETPLACE       │          │   ASSET             │
└──────────┬──────────┘          └──────────┬──────────┘
           │                                │
           │                                │
    ┌──────┴──────┐                        │
    │             │                        │
    ▼             ▼                        ▼
┌─────────┐  ┌─────────┐          ┌─────────────────┐
│ Search  │  │  View   │          │ Upload Asset    │
│ Filter  │  │ Details │          │ Information     │
└────┬────┘  └────┬────┘          └────────┬────────┘
     │            │                        │
     │            │                        ▼
     │            │               ┌─────────────────┐
     │            │               │ Generate        │
     │            │               │ Poseidon Hash   │
     │            │               └────────┬────────┘
     │            │                        │
     │            │                        ▼
     │            │               ┌─────────────────┐
     │            │               │ Check Duplicate │
     │            │               │ (ZK Circuit)    │
     │            │               └────────┬────────┘
     │            │                        │
     │            │               ┌────────┴────────┐
     │            │               │                 │
     │            │           NOT FOUND         FOUND
     │            │               │                 │
     │            │               ▼                 ▼
     │            │        ┌─────────────┐   ┌──────────┐
     │            │        │ Generate ZK │   │ REJECT:  │
     │            │        │ Proof       │   │Duplicate │
     │            │        └──────┬──────┘   └──────────┘
     │            │               │
     │            │               ▼
     │            │        ┌─────────────────┐
     │            │        │ Submit to       │
     │            │        │ Stellar Soroban │
     │            │        └──────┬──────────┘
     │            │               │
     │            │               ▼
     │            │        ┌─────────────────┐
     │            │        │ Verify & Register│
     │            │        └──────┬──────────┘
     │            │               │
     │            └───────────────┴──────┐
     │                                   │
     ▼                                   ▼
┌──────────────────────────────────────────────┐
│         SELECT ASSET FOR BRIDGING            │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
          ┌────────────────┐
          │ Choose Target  │
          │ Chain          │
          └────────┬───────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
    ▼              ▼              ▼
┌─────────┐  ┌─────────┐  ┌──────────┐
│Ethereum │  │ Polygon │  │  Other   │
└────┬────┘  └────┬────┘  └────┬─────┘
     └────────────┴────────────┘
                  │
                  ▼
         ┌────────────────┐
         │ Generate       │
         │ Bridge Proof   │
         └────────┬───────┘
                  │
                  ▼
         ┌────────────────┐
         │ Lock Asset on  │
         │ Source Chain   │
         └────────┬───────┘
                  │
                  ▼
         ┌────────────────┐
         │ Submit ZK Proof│
         │ to Bridge      │
         └────────┬───────┘
                  │
                  ▼
         ┌────────────────┐
         │ Mint Asset on  │
         │ Target Chain   │
         └────────┬───────┘
                  │
                  ▼
         ┌────────────────┐
         │ ✅ Bridge      │
         │    Complete    │
         └────────────────┘
```

---

## 📂 Project Structure

```
frontend/
│
├── public/
│   ├── favicon.ico
│   ├── logo.svg
│   └── assets/
│       ├── images/
│       └── icons/
│
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── Header.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Button.jsx
│   │   │   ├── Modal.jsx
│   │   │   └── Loading.jsx
│   │   │
│   │   ├── wallet/
│   │   │   ├── WalletConnect.jsx
│   │   │   ├── FreighterConnect.jsx
│   │   │   ├── MetaMaskConnect.jsx
│   │   │   └── WalletDisplay.jsx
│   │   │
│   │   ├── rwa/
│   │   │   ├── AssetCard.jsx
│   │   │   ├── AssetList.jsx
│   │   │   ├── AssetDetails.jsx
│   │   │   ├── AssetForm.jsx
│   │   │   ├── SearchBar.jsx
│   │   │   └── FilterPanel.jsx
│   │   │
│   │   ├── bridge/
│   │   │   ├── BridgeInterface.jsx
│   │   │   ├── ChainSelector.jsx
│   │   │   ├── ProofGenerator.jsx
│   │   │   ├── BridgeStatus.jsx
│   │   │   ├── GasEstimator.jsx
│   │   │   └── TransactionHistory.jsx
│   │   │
│   │   └── zk/
│   │       ├── ProofDisplay.jsx
│   │       ├── CircuitLoader.jsx
│   │       └── VerificationStatus.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Marketplace.jsx
│   │   ├── ListAsset.jsx
│   │   ├── AssetDetail.jsx
│   │   ├── Bridge.jsx
│   │   ├── Portfolio.jsx
│   │   └── Profile.jsx
│   │
│   ├── hooks/
│   │   ├── useWallet.js
│   │   ├── useStellar.js
│   │   ├── useEthereum.js
│   │   ├── useZKProof.js
│   │   ├── useBridge.js
│   │   └── useRWA.js
│   │
│   ├── services/
│   │   ├── stellar/
│   │   │   ├── sorobanClient.js
│   │   │   └── freighterService.js
│   │   │
│   │   ├── ethereum/
│   │   │   ├── web3Client.js
│   │   │   └── contractService.js
│   │   │
│   │   ├── zk/
│   │   │   ├── circuitLoader.js
│   │   │   ├── proofGenerator.js
│   │   │   ├── merkleTree.js
│   │   │   └── poseidonHash.js
│   │   │
│   │   ├── bridge/
│   │   │   ├── bridgeService.js
│   │   │   ├── crossChainValidator.js
│   │   │   └── eventListener.js
│   │   │
│   │   └── api/
│   │       ├── rwaApi.js
│   │       ├── marketplaceApi.js
│   │       └── analyticsApi.js
│   │
│   ├── utils/
│   │   ├── formatters.js
│   │   ├── validators.js
│   │   ├── constants.js
│   │   ├── errorHandling.js
│   │   └── localStorage.js
│   │
│   ├── contexts/
│   │   ├── WalletContext.jsx
│   │   ├── ThemeContext.jsx
│   │   └── NotificationContext.jsx
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   ├── variables.css
│   │   └── components/
│   │
│   ├── circuits/                      # ZK Circuit artifacts
│   │   ├── non_membership.wasm
│   │   ├── verification_key.json
│   │   └── circuit_final.zkey
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── routes.jsx
│
├── tests/
│   ├── unit/
│   │   ├── components.test.js
│   │   ├── hooks.test.js
│   │   └── services.test.js
│   │
│   ├── integration/
│   │   ├── wallet.test.js
│   │   ├── bridge.test.js
│   │   └── rwa.test.js
│   │
│   └── e2e/
│       ├── user-flows.test.js
│       └── bridge-flow.test.js
│
├── scripts/
│   ├── build-circuits.js
│   ├── deploy-contracts.js
│   └── generate-abi.js
│
├── .env.example
├── .eslintrc.js
├── .prettierrc
├── package.json
├── vite.config.js                     # or next.config.js
├── tailwind.config.js
└── README.md                          # This file
```

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | React 18 / Next.js 14 | UI components & routing |
| **State Management** | Zustand / Redux Toolkit | Application state |
| **Styling** | Tailwind CSS | Responsive design |
| **Blockchain** | Stellar SDK, Ethers.js | Blockchain interactions |
| **ZK Proofs** | SnarkJS, Circom | Zero-knowledge proofs |
| **Wallet** | Freighter, MetaMask | Wallet integrations |
| **Build Tool** | Vite / Webpack | Fast development builds |
| **Testing** | Vitest, React Testing Library | Unit & integration tests |
| **E2E Testing** | Playwright / Cypress | End-to-end testing |

---

## 🚀 Quick Start

### Prerequisites

```bash
# Node.js 18+ required
node --version

# Install pnpm (recommended) or npm
npm install -g pnpm
```

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/rwa-marketplace-frontend.git
cd rwa-marketplace-frontend

# Install dependencies
pnpm install

# Copy environment variables
cp .env.example .env

# Edit environment variables
nano .env
```

### Environment Variables

```bash
# .env
# Stellar Network
VITE_STELLAR_NETWORK=testnet
VITE_STELLAR_HORIZON_URL=https://horizon-testnet.stellar.org
VITE_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
VITE_RWA_CONTRACT_ID=CCXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# Ethereum Network
VITE_ETHEREUM_NETWORK=sepolia
VITE_ETHEREUM_RPC_URL=https://sepolia.infura.io/v3/YOUR_INFURA_KEY
VITE_BRIDGE_CONTRACT_ADDRESS=0x...

# Polygon Network (optional)
VITE_POLYGON_RPC_URL=https://rpc-mumbai.maticvigil.com
VITE_POLYGON_BRIDGE_ADDRESS=0x...

# API Endpoints
VITE_API_BASE_URL=https://api.rwa-marketplace.io
VITE_IPFS_GATEWAY=https://ipfs.io/ipfs/

# ZK Circuit Paths
VITE_CIRCUIT_WASM_PATH=/circuits/non_membership.wasm
VITE_VERIFICATION_KEY_PATH=/circuits/verification_key.json
VITE_PROVING_KEY_PATH=/circuits/circuit_final.zkey

# Feature Flags
VITE_ENABLE_BRIDGE=true
VITE_ENABLE_ANALYTICS=true
VITE_DEBUG_MODE=false
```

### Development

```bash
# Start development server
pnpm dev

# Open in browser
# http://localhost:5173
```

### Build

```bash
# Production build
pnpm build

# Preview production build
pnpm preview
```

### Testing

```bash
# Run unit tests
pnpm test

# Run tests in watch mode
pnpm test:watch

# Run E2E tests
pnpm test:e2e

# Generate coverage report
pnpm test:coverage
```

---

## 📖 Usage Guide

### 1. Connect Wallet

```javascript
// Using the useWallet hook
import { useWallet } from '@/hooks/useWallet';

function WalletButton() {
  const { connect, disconnect, account, isConnected } = useWallet();

  return (
    <button onClick={() => isConnected ? disconnect() : connect('freighter')}>
      {isConnected ? `${account.slice(0, 6)}...` : 'Connect Wallet'}
    </button>
  );
}
```

### 2. List a New RWA Asset

```javascript
import { useRWA } from '@/hooks/useRWA';
import { useZKProof } from '@/hooks/useZKProof';

function ListAssetForm() {
  const { listAsset } = useRWA();
  const { generateProof, checkDuplicate } = useZKProof();

  const handleSubmit = async (assetData) => {
    // 1. Check if asset already exists (ZK proof)
    const isDuplicate = await checkDuplicate(assetData);
    
    if (isDuplicate) {
      alert('Asset already registered!');
      return;
    }

    // 2. Generate ZK proof of uniqueness
    const proof = await generateProof(assetData);

    // 3. Submit to blockchain
    const txHash = await listAsset(assetData, proof);
    
    console.log('Asset listed! Tx:', txHash);
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* Form fields */}
    </form>
  );
}
```

### 3. Bridge Asset Cross-Chain

```javascript
import { useBridge } from '@/hooks/useBridge';

function BridgeInterface() {
  const { bridge, estimateGas, getStatus } = useBridge();

  const handleBridge = async (assetId, targetChain) => {
    // 1. Estimate gas costs
    const gasEstimate = await estimateGas(assetId, targetChain);
    console.log('Gas estimate:', gasEstimate);

    // 2. Generate bridge proof
    const proof = await generateBridgeProof(assetId);

    // 3. Execute bridge transaction
    const txHash = await bridge({
      assetId,
      sourceChain: 'stellar',
      targetChain: targetChain,
      proof: proof
    });

    // 4. Monitor status
    const status = await getStatus(txHash);
    console.log('Bridge status:', status);
  };

  return (
    <div>
      {/* Bridge UI */}
    </div>
  );
}
```

### 4. Browse RWA Marketplace

```javascript
import { useRWA } from '@/hooks/useRWA';

function Marketplace() {
  const { assets, searchAssets, filterAssets } = useRWA();

  const handleSearch = async (query) => {
    const results = await searchAssets(query);
    // Display results
  };

  return (
    <div>
      <SearchBar onSearch={handleSearch} />
      <FilterPanel onFilter={filterAssets} />
      <AssetList assets={assets} />
    </div>
  );
}
```

---

## 🔐 ZK-Proof Integration

### Client-Side Proof Generation

```javascript
// services/zk/proofGenerator.js
import { groth16 } from 'snarkjs';
import { buildMerkleTree } from './merkleTree';
import { poseidonHash } from './poseidonHash';

export async function generateNonMembershipProof(newAsset, existingAssets) {
  // 1. Hash the new asset
  const newAssetHash = poseidonHash(newAsset);

  // 2. Build Merkle tree from existing assets
  const tree = buildMerkleTree(existingAssets);

  // 3. Find empty slot
  const emptySlotIndex = findEmptySlot(tree);

  // 4. Generate Merkle proof
  const merklePath = tree.getProof(emptySlotIndex);

  // 5. Prepare circuit inputs
  const input = {
    root: tree.root,
    newAgentHash: newAssetHash,
    pathElements: merklePath.pathElements,
    pathIndices: merklePath.pathIndices,
    emptySlotIndex: emptySlotIndex
  };

  // 6. Generate ZK proof
  const { proof, publicSignals } = await groth16.fullProve(
    input,
    '/circuits/non_membership.wasm',
    '/circuits/circuit_final.zkey'
  );

  return { proof, publicSignals };
}
```

### Proof Verification (On-Chain)

```javascript
// services/stellar/sorobanClient.js
import * as StellarSDK from 'stellar-sdk';

export async function verifyAndRegisterAsset(proof, assetData) {
  const server = new StellarSDK.Server(process.env.VITE_SOROBAN_RPC_URL);
  
  // Contract ID from environment
  const contractId = process.env.VITE_RWA_CONTRACT_ID;

  // Build transaction
  const contract = new StellarSDK.Contract(contractId);
  
  const transaction = new StellarSDK.TransactionBuilder(account, {
    fee: StellarSDK.BASE_FEE,
    networkPassphrase: StellarSDK.Networks.TESTNET
  })
    .addOperation(
      contract.call(
        'register_asset',
        StellarSDK.xdr.ScVal.scvBytes(assetData.hash),
        StellarSDK.xdr.ScVal.scvBool(proof.isValid),
        StellarSDK.xdr.ScVal.scvBytes(proof.newRoot)
      )
    )
    .setTimeout(30)
    .build();

  // Sign and submit
  transaction.sign(keypair);
  const result = await server.submitTransaction(transaction);
  
  return result.hash;
}
```

---

## 🌉 Bridge Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    CROSS-CHAIN BRIDGE FLOW                      │
└─────────────────────────────────────────────────────────────────┘

Source Chain (Stellar)              Bridge Layer              Target Chain (Ethereum)
─────────────────────              ─────────────              ───────────────────────

┌─────────────────┐                                          ┌─────────────────┐
│  RWA Asset      │                                          │  Wrapped Asset  │
│  (Native Token) │                                          │  (ERC-20)       │
└────────┬────────┘                                          └────────▲────────┘
         │                                                            │
         │ 1. Lock Asset                                             │
         ▼                                                            │
┌─────────────────┐                                                  │
│  Lock Contract  │                                                  │
│  (Soroban)      │                                                  │
└────────┬────────┘                                                  │
         │                                                            │
         │ 2. Emit Lock Event                                        │
         │                                                            │
         ▼                                                            │
    ┌────────────────────────────────┐                               │
    │  Generate ZK Proof             │                               │
    │  - Asset ownership             │                               │
    │  - Lock confirmation           │                               │
    │  - Merkle root inclusion       │                               │
    └────────────┬───────────────────┘                               │
                 │                                                    │
                 │ 3. Submit Proof                                   │
                 ▼                                                    │
         ┌──────────────┐                                            │
         │  Bridge      │                                            │
         │  Validator   │                                            │
         │  (Off-chain) │                                            │
         └──────┬───────┘                                            │
                │                                                     │
                │ 4. Verify ZK Proof                                 │
                │                                                     │
                ▼                                                     │
         ┌──────────────┐                                            │
         │  Relay       │                                            │
         │  Transaction │                                            │
         └──────┬───────┘                                            │
                │                                                     │
                │ 5. Call Mint Function                              │
                └─────────────────────────────────────────────────────┘
```

---

## 🎨 UI Components

### Asset Card Component

```jsx
// components/rwa/AssetCard.jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';

export function AssetCard({ asset }) {
  const navigate = useNavigate();
  const [isHovered, setIsHovered] = useState(false);

  return (
    <div 
      className="bg-white rounded-lg shadow-md hover:shadow-xl transition-shadow p-4 cursor-pointer"
      onMouseEnter={() => setIsHovered(true)}
      onMouseLeave={() => setIsHovered(false)}
      onClick={() => navigate(`/asset/${asset.id}`)}
    >
      <img 
        src={asset.imageUrl} 
        alt={asset.name}
        className="w-full h-48 object-cover rounded-md"
      />
      
      <div className="mt-4">
        <h3 className="text-xl font-bold">{asset.name}</h3>
        <p className="text-gray-600 mt-2">{asset.description}</p>
        
        <div className="mt-4 flex justify-between items-center">
          <span className="text-2xl font-bold text-blue-600">
            {asset.price} XLM
          </span>
          <span className="px-3 py-1 bg-green-100 text-green-800 rounded-full text-sm">
            {asset.category}
          </span>
        </div>

        {isHovered && (
          <div className="mt-4 flex gap-2">
            <button className="flex-1 bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700">
              View Details
            </button>
            <button className="flex-1 bg-gray-200 text-gray-800 px-4 py-2 rounded-md hover:bg-gray-300">
              Bridge
            </button>
          </div>
        )}
      </div>
    </div>
  );
}
```

### Bridge Interface Component

```jsx
// components/bridge/BridgeInterface.jsx
import { useState } from 'react';
import { useBridge } from '@/hooks/useBridge';
import { ChainSelector } from './ChainSelector';
import { GasEstimator } from './GasEstimator';

export function BridgeInterface({ asset }) {
  const [targetChain, setTargetChain] = useState('ethereum');
  const [step, setStep] = useState('select'); // select, confirm, processing, complete
  const { bridge, estimateGas } = useBridge();

  const handleBridge = async () => {
    setStep('processing');
    try {
      await bridge(asset.id, targetChain);
      setStep('complete');
    } catch (error) {
      console.error('Bridge failed:', error);
      setStep('select');
    }
  };

  return (
    <div className="max-w-2xl mx-auto bg-white rounded-lg shadow-lg p-6">
      <h2 className="text-2xl font-bold mb-6">Bridge Asset</h2>

      {step === 'select' && (
        <>
          <ChainSelector 
            selected={targetChain}
            onChange={setTargetChain}
          />
          <GasEstimator 
            assetId={asset.id}
            targetChain={targetChain}
          />
          <button 
            onClick={handleBridge}
            className="w-full mt-6 bg-blue-600 text-white px-6 py-3 rounded-md hover:bg-blue-700"
          >
            Bridge to {targetChain}
          </button>
        </>
      )}

      {step === 'processing' && (
        <div className="text-center py-12">
          <div className="animate-spin rounded-full h-16 w-16 border-b-2 border-blue-600 mx-auto"></div>
          <p className="mt-4 text-gray-600">Generating ZK proof and bridging asset...</p>
        </div>
      )}

      {step === 'complete' && (
        <div className="text-center py-12">
          <div className="text-green-600 text-6xl mb-4">✓</div>
          <h3 className="text-2xl font-bold text-green-600">Bridge Complete!</h3>
          <p className="mt-4 text-gray-600">Your asset is now available on {targetChain}</p>
        </div>
      )}
    </div>
  );
}
```

---

## 🧪 Testing

### Component Testing

```javascript
// tests/unit/AssetCard.test.js
import { render, screen, fireEvent } from '@testing-library/react';
import { AssetCard } from '@/components/rwa/AssetCard';

describe('AssetCard', () => {
  const mockAsset = {
    id: '1',
    name: 'Real Estate Token',
    description: 'Commercial property in NYC',
    price: '1000',
    category: 'Real Estate',
    imageUrl: '/test.jpg'
  };

  it('renders asset information correctly', () => {
    render(<AssetCard asset={mockAsset} />);
    
    expect(screen.getByText('Real Estate Token')).toBeInTheDocument();
    expect(screen.getByText('1000 XLM')).toBeInTheDocument();
  });

  it('shows action buttons on hover', () => {
    render(<AssetCard asset={mockAsset} />);
    
    const card = screen.getByText('Real Estate Token').closest('div');
    fireEvent.mouseEnter(card);
    
    expect(screen.getByText('View Details')).toBeInTheDocument();
    expect(screen.getByText('Bridge')).toBeInTheDocument();
  });
});
```

### Integration Testing

```javascript
// tests/integration/bridge.test.js
import { renderHook, waitFor } from '@testing-library/react';
import { useBridge } from '@/hooks/useBridge';

describe('Bridge Integration', () => {
  it('should bridge asset successfully', async () => {
    const { result } = renderHook(() => useBridge());

    await waitFor(async () => {
      const txHash = await result.current.bridge('asset-123', 'ethereum');
      expect(txHash).toBeDefined();
    });
  });

  it('should estimate gas correctly', async () => {
    const { result } = renderHook(() => useBridge());

    const estimate = await result.current.estimateGas('asset-123', 'ethereum');
    expect(estimate).toHaveProperty('gasLimit');
    expect(estimate).toHaveProperty('gasPrice');
  });
});
```

---

## 🚢 Deployment

### Vercel (Recommended for Next.js)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Production deployment
vercel --prod
```

### Netlify

```bash
# Build command
pnpm build

# Publish directory
dist

# Deploy
netlify deploy --prod
```

### Docker

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "preview"]
```

```bash
# Build and run
docker build -t rwa-frontend .
docker run -p 3000:3000 rwa-frontend
```

---

## 📊 Performance Optimization

### Code Splitting

```javascript
// Lazy load heavy components
import { lazy, Suspense } from 'react';

const BridgeInterface = lazy(() => import('@/components/bridge/BridgeInterface'));
const ProofGenerator = lazy(() => import('@/components/zk/ProofGenerator'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <BridgeInterface />
    </Suspense>
  );
}
```

### Circuit Caching

```javascript
// Cache compiled circuits
const circuitCache = new Map();

export async function loadCircuit(circuitPath) {
  if (circuitCache.has(circuitPath)) {
    return circuitCache.get(circuitPath);
  }

  const circuit = await fetch(circuitPath).then(r => r.arrayBuffer());
  circuitCache.set(circuitPath, circuit);
  
  return circuit;
}
```

---

## 🔒 Security Best Practices

1. **Never store private keys in frontend code**
2. **Validate all user inputs**
3. **Use HTTPS for all API calls**
4. **Implement rate limiting on proof generation**
5. **Sanitize data before displaying**
6. **Use Content Security Policy headers**
7. **Audit smart contract addresses before interactions**

---

## 📚 Resources

- [Stellar Documentation](https://developers.stellar.org/)
- [Ethereum Documentation](https://ethereum.org/developers)
- [SnarkJS Documentation](https://github.com/iden3/snarkjs)
- [Circom Documentation](https://docs.circom.io/)
- [React Documentation](https://react.dev/)

---

## 🤝 Contributing

Contributions welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📄 License

MIT License - See [LICENSE](LICENSE)

---

## 📧 Support

- **Issues:** [GitHub Issues](https://github.com/yourusername/rwa-frontend/issues)
- **Discord:** [Join our community](https://discord.gg/rwa)
- **Email:** support@rwa-marketplace.io

---

**Built with privacy. Powered by zero-knowledge proofs.**

🌉 Cross-Chain | 🔐 ZK-Proofs | 🏦 RWA | ⚡ Fast & Secure
