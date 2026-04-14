# Solana Dev Starter

A minimal repository for Solana development on devnet.

## Purpose
This repo exists to support my Solana blockchain development and testing on devnet.

## Getting Started

```bash
# Clone this repo
git clone https://github.com/YOUR-USERNAME/solana-dev-starter.git

# Install Solana CLI (if not installed)
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"

# Set devnet
solana config set --url https://api.devnet.solana.com

# Check balance
solana balance

# Airdrop (when faucet allows)
solana airdrop 2


### Optional: Add a couple of files to make it look more real (recommended)

After creating the repo, add these files:

**1. Create `.gitignore`**


**2. Create a simple `hello-solana.js`**
```javascript
// Simple Solana connection test
const web3 = require('@solana/web3.js');

async function main() {
  const connection = new web3.Connection(
    web3.clusterApiUrl('devnet'),
    'confirmed'
  );
  
  console.log("✅ Connected to Solana Devnet");
  console.log("Current slot:", await connection.getSlot());
}

main().catch(console.error);

{
  "name": "solana-dev-starter",
  "version": "0.1.0",
  "description": "Solana development starter",
  "scripts": {
    "test": "node hello-solana.js"
  },
  "dependencies": {
    "@solana/web3.js": "^1.95.0"
  }
}

git clone https://github.com/YOUR-USERNAME/solana-dev-starter.git
cd solana-dev-starter

# Add the files above, then:
git add .
git commit -m "Initial commit - Solana dev starter"
git push
