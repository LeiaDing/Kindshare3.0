# Kindshare 3.0 (`feature/web3`)

A community marketplace where neighbours list unused items and trade them with each other. This branch adds a Web3 payment option: buyers can pay sellers directly from MetaMask with **KSTT (Kind Share Token)**, an ERC-20 token on the Ethereum **Sepolia** test network.

The Web3 code lives only on this branch. The `main` branch has the marketplace with cash on delivery and card payments.

> KSTT is a test network token with no monetary value.

## What this branch adds

- **`KindToken.sol`**: an ERC-20 contract built on OpenZeppelin, with owner-only minting, burning, batch transfer and ERC-2612 permit
- **Pay with KSTT at checkout**: a wallet-to-wallet transfer signed by the buyer in MetaMask
- **Selling for every user**: any signed-in user can create a product and see their own listings under "My Products"
- **Hardhat setup and scripts** to compile and deploy the contract, mint test tokens and check balances

The marketplace features from `main` are still here: product search and filters, cart, orders, reviews, invoices, the admin dashboard, cash on delivery and Stripe checkout.

## How a KSTT payment works

The payment runs in the browser, in [`PaymentMethod.jsx`](frontend/src/components/cart/PaymentMethod.jsx). The backend never holds the buyer's key or tokens.

```mermaid
sequenceDiagram
    actor Buyer
    participant UI as React checkout
    participant MM as MetaMask
    participant KT as KindToken (Sepolia)
    participant API as Express API

    Buyer->>UI: Choose KSTT and continue
    UI->>MM: Connect wallet and check network
    UI->>KT: balanceOf(buyer)
    UI->>MM: transfer(seller, total)
    Buyer->>MM: Confirm
    MM->>KT: Signed transaction
    KT-->>UI: Receipt after confirmation
    UI->>API: Create order
```

1. The page connects to MetaMask and asks the buyer to switch if the wallet is not on Sepolia (chain ID `11155111`).
2. It reads the seller's address from the `sellerWallet` field of the first item in the cart.
3. It checks that the buyer's KSTT balance covers the order total, including shipping and tax. One unit of price equals one KSTT.
4. The buyer signs `transfer(seller, total)`, and the tokens move straight from the buyer's wallet to the seller's.
5. After the transaction is confirmed, the page sends the order to the backend.

## Smart contract

| | |
|---|---|
| Source | [`backend/contracts/KindToken.sol`](backend/contracts/KindToken.sol) |
| Name / symbol | Kind Share Token / KSTT |
| Standard | ERC-20 with ERC-2612 permit, 18 decimals |
| Initial supply | 10,000,000 KSTT, minted to the deployer |
| Network | Sepolia |
| Configured address | [`0x6d87bCE47B5A08E9F453A515F5548509d737743C`](https://sepolia.etherscan.io/address/0x6d87bCE47B5A08E9F453A515F5548509d737743C) |
| Compiler | Solidity 0.8.20, optimizer on (200 runs) |

| Function | Who can call it | Purpose |
|---|---|---|
| `mint(to, amount)` | Contract owner | Create new tokens |
| `transfer`, `transferFrom` | Token holder / approved spender | Standard ERC-20 transfers, plus a `TokenTransferred` event |
| `burn`, `burnFrom` | Token holder / approved spender | Destroy tokens |
| `batchTransfer(recipients, amounts)` | Token holder | Send to up to 200 addresses in one transaction |
| `getBalance`, `hasEnoughBalance` | Anyone | Read-only balance helpers |

## Tech stack

- **Frontend**: React 18, Redux Toolkit, React Router, MDBReact, ethers 6
- **Backend**: Node.js (ES modules), Express, MongoDB with Mongoose, JWT, Stripe, Cloudinary, Nodemailer
- **Web3**: Solidity, OpenZeppelin Contracts 5, Hardhat, ethers 5 (scripts), MetaMask

## Project structure

```text
Kindshare3.0/
├── backend/
│   ├── app.js
│   ├── config/            # Database, environment and Web3 configuration
│   ├── contracts/         # KindToken.sol
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── scripts/           # deploy.cjs
│   ├── seeder/
│   └── utils/
├── frontend/
│   └── src/
│       ├── components/    # Pages, including cart/PaymentMethod.jsx
│       ├── hooks/
│       └── redux/
├── artifacts/             # Hardhat build output
├── hardhat.config.cjs
├── mintToken.cjs          # Mint test tokens
├── checkBalance.cjs       # Read token balances
└── verifyContract.cjs     # Check that the contract exists on Sepolia
```

## Getting started

### Prerequisites

- Node.js and npm
- MongoDB, local or hosted
- For KSTT payments: a browser with MetaMask, and two Sepolia wallets (buyer and seller). The buyer needs some KSTT, plus Sepolia ETH for gas.

### Install

```bash
git clone -b feature/web3 https://github.com/LeiaDing/Kindshare3.0.git
cd Kindshare3.0
npm install

cd frontend
npm install
cd ..
```

### Configure

The backend and the Hardhat scripts read `backend/config/config.env`. Use your own values, and never commit real keys.

```env
PORT=4000
NODE_ENV=DEVELOPMENT
FRONTEND_URL=http://localhost:3000

DB_LOCAL_URI=<mongodb_uri_for_development>
DB_URI=<mongodb_uri_for_production>

JWT_SECRET=<random_secret>
JWT_EXPIRES_TIME=7d
COOKIE_EXPIRES_TIME=7

STRIPE_SECRET_KEY=<stripe_secret_key>
STRIPE_WEBHOOK_SECRET=<stripe_webhook_secret>

SMTP_HOST=<smtp_host>
SMTP_PORT=<smtp_port>
SMTP_EMAIL=<smtp_user>
SMTP_PASSWORD=<smtp_password>
SMTP_FROM_EMAIL=<from_email>
SMTP_FROM_NAME=<from_name>

CLOUDINARY_CLOUD_NAME=<cloud_name>
CLOUDINARY_API_KEY=<api_key>
CLOUDINARY_API_SECRET=<api_secret>

# Web3
SEPOLIA_RPC_URL=<sepolia_rpc_url>
PRIVATE_KEY=<private_key_of_a_test_only_wallet>
ETHERSCAN_API_KEY=<etherscan_api_key>
CONTRACT_ADDRESS=<deployed_kindtoken_address>
```

The frontend reads the contract address from `frontend/.env`:

```env
REACT_APP_CONTRACT_ADDRESS=<deployed_kindtoken_address>
```

### Run

```bash
# Backend, from the project root: http://localhost:4000
npm run dev

# Frontend, in a second terminal: http://localhost:3000
cd frontend
npm start
```

`npm run seeder` loads sample products. Check the script before you run it, because seeding replaces existing products.

## Working with the contract

Run these from the project root. Deploying and minting need Sepolia ETH in the wallet that `PRIVATE_KEY` belongs to.

```bash
npx hardhat compile
npx hardhat run backend/scripts/deploy.cjs --network sepolia
node verifyContract.cjs
node mintToken.cjs
node checkBalance.cjs
```

- `deploy.cjs` writes the new address to `backend/config/config.env`. Copy it to `frontend/.env` as well.
- `mintToken.cjs` and `checkBalance.cjs` use wallet addresses written in the scripts, so change them to your own first. Only the contract owner can mint.

## Try a KSTT payment

1. Set `sellerWallet` on the product to the seller's Sepolia address. The product form does not have this field yet, so set it in MongoDB. (`updateProducts.cjs` sets one address on every product.)
2. Add the KSTT contract address to MetaMask as a custom token to see balances.
3. Sign in, add the product to the cart, and complete the shipping step.
4. Choose the KSTT option on the payment page and confirm in MetaMask.
5. Compare the two wallets: the buyer's KSTT balance goes down and the seller's goes up by the same amount.

## Current limitations

- **Order record after a KSTT payment**: the order model accepts only `COD` and `Card` as payment methods, so the backend can reject the order even though the token transfer succeeded.
- **One seller per payment**: the full total goes to the seller of the first item in the cart.
- **No on-chain check on the server**: the backend does not verify the transaction before it handles the order.
- **Backend wallet API is unfinished**: the routes in `backend/routes/web3.js` (linking a wallet, welcome tokens, server-side transfers) are not connected to any page, and their code targets ethers 6 while the backend installs ethers 5.

## License

ISC, as declared in `package.json`.
