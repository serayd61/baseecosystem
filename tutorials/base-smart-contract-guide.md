# 🔵 Complete Guide to Smart Contract Development on Base

*A comprehensive guide for developers building smart contracts on Base blockchain.*

## 📋 Table of Contents

1. [What is Base Network?](#what-is-base-network)
2. [Development Environment Setup](#development-environment-setup)
3. [Your First Smart Contract](#your-first-smart-contract)
4. [Deploying to Base Mainnet](#deploying-to-base-mainnet)
5. [Contract Verification](#contract-verification)
6. [Best Practices](#best-practices)
7. [Advanced Patterns](#advanced-patterns)

---

## What is Base Network?

Base is a Layer 2 (L2) blockchain developed by Coinbase. Built on the OP Stack, it's fully compatible with Ethereum and offers significant advantages for developers.

### Key Benefits

| Feature | Description |
|---------|-------------|
| **Low Gas Fees** | ~10x cheaper than Ethereum mainnet |
| **Fast Transactions** | 2-second block time |
| **EVM Compatible** | Use your existing Solidity code |
| **Secure** | Inherits Ethereum's security |
| **Coinbase Integration** | Access to millions of users |
| **OP Stack** | Part of the Superchain ecosystem |

### Network Configuration

```
Network Name: Base Mainnet
Chain ID: 8453
Currency: ETH
RPC URL: https://mainnet.base.org
Block Explorer: https://basescan.org
```

### Testnet (Base Sepolia)

```
Network Name: Base Sepolia
Chain ID: 84532
Currency: ETH
RPC URL: https://sepolia.base.org
Block Explorer: https://sepolia.basescan.org
Faucet: https://www.coinbase.com/faucets/base-ethereum-goerli-faucet
```

---

## Development Environment Setup

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Git
- A wallet with Base ETH

### 1. Create New Project

```bash
mkdir my-base-project
cd my-base-project
npm init -y
```

### 2. Install Dependencies

```bash
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox dotenv
npm install @openzeppelin/contracts
```

### 3. Initialize Hardhat

```bash
npx hardhat init
# Select: Create a JavaScript project
```

### 4. Configure Hardhat

Replace `hardhat.config.js`:

```javascript
require('@nomicfoundation/hardhat-toolbox');
require('dotenv').config();

const PRIVATE_KEY = process.env.PRIVATE_KEY || '';
const BASESCAN_API_KEY = process.env.BASESCAN_API_KEY || '';

module.exports = {
  solidity: {
    version: '0.8.20',
    settings: {
      optimizer: {
        enabled: true,
        runs: 200,
      },
    },
  },
  networks: {
    base: {
      url: 'https://mainnet.base.org',
      accounts: PRIVATE_KEY ? [PRIVATE_KEY] : [],
      chainId: 8453,
      gasPrice: 'auto',
    },
    baseSepolia: {
      url: 'https://sepolia.base.org',
      accounts: PRIVATE_KEY ? [PRIVATE_KEY] : [],
      chainId: 84532,
      gasPrice: 'auto',
    },
  },
  etherscan: {
    apiKey: {
      base: BASESCAN_API_KEY,
      baseSepolia: BASESCAN_API_KEY,
    },
    customChains: [
      {
        network: 'base',
        chainId: 8453,
        urls: {
          apiURL: 'https://api.basescan.org/api',
          browserURL: 'https://basescan.org',
        },
      },
      {
        network: 'baseSepolia',
        chainId: 84532,
        urls: {
          apiURL: 'https://api-sepolia.basescan.org/api',
          browserURL: 'https://sepolia.basescan.org',
        },
      },
    ],
  },
};
```

### 5. Environment Variables

Create `.env` file:

```env
PRIVATE_KEY=your_private_key_without_0x_prefix
BASESCAN_API_KEY=your_basescan_api_key
```

⚠️ **IMPORTANT:** Never commit `.env` to version control!

```bash
echo ".env" >> .gitignore
```

---

## Your First Smart Contract

### Simple ERC20 Token

Create `contracts/BaseToken.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Burnable.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/Pausable.sol";

/**
 * @title BaseToken
 * @dev A simple ERC20 token for Base Network
 * @author Your Name
 */
contract BaseToken is ERC20, ERC20Burnable, Ownable, Pausable {
    uint256 public constant MAX_SUPPLY = 1_000_000_000 * 10**18; // 1 billion tokens
    
    event TokensMinted(address indexed to, uint256 amount);
    
    constructor() ERC20("Base Token", "BTKN") Ownable() {
        // Initial supply: 10% to deployer
        _mint(msg.sender, 100_000_000 * 10**18);
    }
    
    /**
     * @dev Mint new tokens (owner only)
     * @param to Recipient address
     * @param amount Amount to mint
     */
    function mint(address to, uint256 amount) external onlyOwner {
        require(totalSupply() + amount <= MAX_SUPPLY, "Exceeds max supply");
        _mint(to, amount);
        emit TokensMinted(to, amount);
    }
    
    /**
     * @dev Pause all transfers
     */
    function pause() external onlyOwner {
        _pause();
    }
    
    /**
     * @dev Unpause all transfers
     */
    function unpause() external onlyOwner {
        _unpause();
    }
    
    /**
     * @dev Hook called before any transfer
     */
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 amount
    ) internal override whenNotPaused {
        super._beforeTokenTransfer(from, to, amount);
    }
}
```

### Compile

```bash
npx hardhat compile
```

---

## Deploying to Base Mainnet

### Create Deploy Script

Create `scripts/deploy.js`:

```javascript
const hre = require('hardhat');

async function main() {
  console.log('🚀 Deploying to Base Network...\n');
  
  // Get deployer
  const [deployer] = await hre.ethers.getSigners();
  console.log('Deployer address:', deployer.address);
  
  // Check balance
  const balance = await deployer.getBalance();
  const balanceInEth = hre.ethers.utils.formatEther(balance);
  console.log('Deployer balance:', balanceInEth, 'ETH');
  
  if (balance.lt(hre.ethers.utils.parseEther('0.001'))) {
    throw new Error('Insufficient ETH balance for deployment');
  }
  
  // Deploy contract
  console.log('\n📝 Deploying BaseToken...');
  const BaseToken = await hre.ethers.getContractFactory('BaseToken');
  const token = await BaseToken.deploy();
  
  console.log('⏳ Waiting for deployment...');
  await token.deployed();
  
  console.log('\n✅ Contract deployed!');
  console.log('Address:', token.address);
  console.log('Transaction:', token.deployTransaction.hash);
  
  // Wait for confirmations
  console.log('\n⏳ Waiting for block confirmations...');
  await token.deployTransaction.wait(5);
  
  // Verify contract
  console.log('\n🔍 Verifying on BaseScan...');
  try {
    await hre.run('verify:verify', {
      address: token.address,
      constructorArguments: [],
    });
    console.log('✅ Contract verified!');
  } catch (error) {
    if (error.message.includes('Already Verified')) {
      console.log('✅ Contract already verified');
    } else {
      console.log('⚠️ Verification failed:', error.message);
    }
  }
  
  console.log('\n🎉 Deployment complete!');
  console.log(`View on BaseScan: https://basescan.org/address/${token.address}`);
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

### Deploy Commands

```bash
# Deploy to Base Sepolia (testnet) first
npx hardhat run scripts/deploy.js --network baseSepolia

# Deploy to Base Mainnet
npx hardhat run scripts/deploy.js --network base
```

---

## Contract Verification

### Automatic Verification (in deploy script)

The deploy script above includes automatic verification.

### Manual Verification

```bash
# Simple contract
npx hardhat verify --network base CONTRACT_ADDRESS

# With constructor arguments
npx hardhat verify --network base CONTRACT_ADDRESS "Arg1" 123

# Complex arguments (create arguments.js file)
npx hardhat verify --network base --constructor-args arguments.js CONTRACT_ADDRESS
```

---

## Best Practices

### 1. Security Patterns

```solidity
// Always use ReentrancyGuard for external calls
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract SecureContract is ReentrancyGuard {
    function withdraw() external nonReentrant {
        // Safe from reentrancy
    }
}
```

### 2. Gas Optimization

```solidity
// Pack variables into single storage slots
struct User {
    uint128 balance;     // 16 bytes
    uint64 lastUpdate;   // 8 bytes  
    uint64 level;        // 8 bytes
    // Total: 32 bytes = 1 storage slot
}

// Use unchecked for safe math operations
function increment(uint256 x) internal pure returns (uint256) {
    unchecked {
        return x + 1; // Saves gas when overflow is impossible
    }
}

// Cache storage reads
function process(uint256 id) external {
    uint256 cachedValue = storageValue; // Read once
    // Use cachedValue multiple times instead of reading storage
}
```

### 3. Events for Off-chain Indexing

```solidity
// Index important parameters for filtering
event Transfer(
    address indexed from,
    address indexed to,
    uint256 amount,
    uint256 timestamp
);
```

### 4. Access Control

```solidity
import "@openzeppelin/contracts/access/AccessControl.sol";

contract RoleBasedContract is AccessControl {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    
    function mint(address to, uint256 amount) external onlyRole(MINTER_ROLE) {
        // Only minters can call this
    }
}
```

---

## Advanced Patterns

### Upgradeable Contracts

```bash
npm install @openzeppelin/contracts-upgradeable @openzeppelin/hardhat-upgrades
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/token/ERC20/ERC20Upgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";

contract BaseTokenV1 is Initializable, ERC20Upgradeable, UUPSUpgradeable {
    /// @custom:oz-upgrades-unsafe-allow constructor
    constructor() {
        _disableInitializers();
    }

    function initialize() public initializer {
        __ERC20_init("Base Token", "BTKN");
        __UUPSUpgradeable_init();
        _mint(msg.sender, 1000000 * 10**18);
    }

    function _authorizeUpgrade(address) internal override {}
}
```

### Multi-sig Integration

For production contracts, consider using:
- [Safe (Gnosis Safe)](https://safe.global/)
- [OpenZeppelin Defender](https://www.openzeppelin.com/defender)

---

## Resources

- [Base Official Documentation](https://docs.base.org)
- [BaseScan](https://basescan.org)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)
- [Hardhat Documentation](https://hardhat.org/docs)
- [Base GitHub](https://github.com/base-org)

## Community

- [Base Discord](https://discord.gg/base)
- [Base Twitter](https://twitter.com/base)
- [Base Builders](https://talent.app/~/earn/base-december)

---

*Created by [serayd61](https://github.com/serayd61) for the Base ecosystem.*

**Happy Building! 🔵**

