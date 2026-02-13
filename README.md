# AI Savings - DeFi Vault with AI-Powered Investment Strategy

A decentralized finance (DeFi) platform that combines ERC-4626 vault architecture with AI-powered investment strategies. Users can deposit tokens, receive personalized investment allocations from AI, and automatically execute multi-token portfolio strategies on-chain.

## 🌟 Features

- **ERC-4626 Compliant Vault**: Industry-standard vault implementation for tokenized yield-bearing positions
- **AI-Powered Investment Advice**: Google Gemini AI integration for personalized token allocation recommendations
- **Multi-Token Basket Strategy**: Automated portfolio management across multiple tokens
- **Chainlink Price Feeds**: Real-time price data for accurate portfolio valuation
- **Uniswap Integration**: Automated token swaps for portfolio rebalancing
- **Next.js Frontend**: Modern, responsive web interface for interacting with smart contracts
- **Emergency Controls**: Pause mechanisms and emergency withdrawal functions for security

## 📁 Project Structure

```
├── contracts/              # Smart contracts
│   ├── Vault.sol          # ERC-4626 vault implementation
│   ├── BasketStrategy.sol # AI-driven multi-token strategy
│   ├── SimpleStrategy.sol # Basic single-token strategy
│   ├── OceanToken.sol     # Base token (OCT)
│   └── IStrategy.sol      # Strategy interface
├── client/                # Next.js frontend application
│   ├── app/              # App router pages and API routes
│   ├── components/       # React components
│   └── hooks/            # Custom React hooks
├── scripts/              # Deployment scripts
├── test/                 # Contract tests
└── ignition/             # Hardhat Ignition deployment modules
```

## 🔧 Smart Contracts Overview

### Vault.sol
ERC-4626 compliant vault that:
- Accepts deposits of the base asset (Ocean Token)
- Mints vault shares representing user ownership
- Delegates funds to investment strategies
- Handles withdrawals and share redemption
- Includes admin controls for strategy management

### BasketStrategy.sol (AIBasketStrategy)
Advanced investment strategy that:
- Allocates funds across multiple tokens based on AI recommendations
- Integrates with Uniswap V3 for automated token swaps
- Uses Chainlink oracles for accurate price feeds
- Supports dynamic rebalancing of portfolio allocations
- Provides real-time portfolio valuation

### OceanToken.sol
ERC-20 token serving as the vault's base asset with 1,000,000 initial supply.

## 🚀 Getting Started

### Prerequisites

- Node.js (v18+)
- npm or yarn
- MetaMask or another Web3 wallet
- Hardhat development environment

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd temp
   ```

2. **Install root dependencies**
   ```bash
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd client
   npm install
   cd ..
   ```

4. **Set up environment variables**
   
   Create `.env` in the root directory:
   ```env
   PRIVATE_KEY=your_wallet_private_key
   INFURA_API_KEY=your_infura_api_key
   ETHERSCAN_API_KEY=your_etherscan_api_key
   ```
   
   Create `client/.env.local`:
   ```env
   GEMINI_API_KEY=your_google_gemini_api_key
   NEXT_PUBLIC_CONTRACT_ADDRESS=deployed_vault_address
   ```

### Compile Smart Contracts

```bash
npx hardhat compile
```

### Run Tests

```bash
npx hardhat test
```

### Deploy Contracts

1. **Start local Hardhat network**
   ```bash
   npx hardhat node
   ```

2. **Deploy contracts (in another terminal)**
   ```bash
   npx hardhat run scripts/deploy.ts --network localhost
   ```

3. **Or use Hardhat Ignition**
   ```bash
   npx hardhat ignition deploy ./ignition/modules/Lock.ts
   ```

### Run Frontend

```bash
cd client
npm run dev
```

The application will be available at `http://localhost:3000`

## 💡 How It Works

1. **User Deposits**: Users deposit Ocean Tokens (OCT) into the vault
2. **AI Recommendation**: Frontend calls Google Gemini API for personalized investment allocation
3. **Strategy Execution**: User approves AI suggestion, which updates the basket strategy allocations
4. **Automated Swaps**: Strategy contract swaps base tokens for target tokens via Uniswap
5. **Portfolio Management**: Funds are allocated across multiple tokens according to AI recommendations
6. **Yield Generation**: Strategy generates returns from portfolio appreciation
7. **Withdrawal**: Users can withdraw their share of the vault's assets at any time

## 🔑 Key Technologies

- **Blockchain**: Ethereum / EVM-compatible chains
- **Smart Contracts**: Solidity ^0.8.20
- **Development Framework**: Hardhat
- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS
- **AI**: Google Gemini API
- **DeFi Protocols**: 
  - OpenZeppelin contracts (ERC-4626, ERC-20)
  - Uniswap V3 for token swaps
  - Chainlink for price feeds

## 📊 API Routes

### POST `/api/ai/suggest`
Get AI-powered investment allocation recommendations

**Request Body:**
```json
{
  "amount": 1000,
  "baseToken": "USDT"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "allocations": [
      {
        "token": "ETH",
        "percentage": 40,
        "amount": 400,
        "tokenAddress": "0x..."
      }
    ],
    "reasons": "Allocation rationale...",
    "estimatedValue": 1000,
    "warnings": "Risk warnings..."
  }
}
```

### GET/POST `/api/contract`
Interact with smart contracts (read contract state, execute transactions)

## 🔐 Security Features

- **Access Control**: Owner and manager roles for administrative functions
- **Reentrancy Guards**: Protection against reentrancy attacks
- **Pausable**: Emergency pause mechanism for critical situations
- **Emergency Withdrawal**: Admin function to rescue funds if needed
- **Safe ERC20**: Protected token transfer operations

## 🧪 Testing

Run the full test suite:
```bash
npx hardhat test
```

Run tests with gas reporting:
```bash
REPORT_GAS=true npx hardhat test
```

Generate coverage report:
```bash
npx hardhat coverage
```

## 📝 License

This project is licensed under GPL-3.0.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## ⚠️ Disclaimer

This is experimental software and should not be used with real funds without thorough auditing. Always perform your own research and testing before deploying to production networks.

## 📞 Support

For questions and support, please open an issue in the GitHub repository.
