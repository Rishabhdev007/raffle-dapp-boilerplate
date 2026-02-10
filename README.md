🚀 Web3 Raffle dApp Boilerplate
Solidity • Hardhat • React

👉 Buy the full boilerplate here (Gumroad – $9):
https://chandanspark060.gumroad.com/l/pnjqrx

A complete, production-ready Web3 Raffle (Lottery) decentralized application starter kit.
Clean code, expandable architecture, and beginner-friendly structure for learning or building real client projects.

✨ Features
🔧 Smart Contract (Solidity)

Fixed ticket price

Enter raffle

Pick winner (owner-only)

Emits events: PlayerEntered, WinnerSelected

Clean & minimal logic for easy modification

⚡ Hardhat Backend

Solidity 0.8.x

Deploy script included

ABI auto-generated

.env.example provided

No networks configured (buyer-friendly)

🎨 React Frontend

Wallet Connect integration

Enter Raffle UI

Player list UI

Ethers.js v6 support

Clean component-based design

📂 Project Structure
raffle-dapp-boilerplate/
│
├── contracts/
│   └── Raffle.sol
│
├── scripts/
│   └── deploy.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── WalletConnect.js
│   │   │   ├── EnterRaffle.js
│   │   │   └── PlayerList.js
│   │   ├── utils/
│   │   │   └── contract.js
│   │   ├── RaffleABI.json
│   │   └── App.js
│   └── package.json
│
├── .env.example
├── hardhat.config.js
└── README.md

🛠 Installation & Setup
Backend (Hardhat)
Install dependencies:
npm install

Compile contracts:
npx hardhat compile

(Optional) Deploy to Testnet:

Rename .env.example → .env

Add the following:

SEPOLIA_RPC=your_rpc_url
PRIVATE_KEY=your_private_key


Run:

npx hardhat run scripts/deploy.js --network sepolia

Frontend (React)
Navigate to frontend folder:
cd frontend

Install dependencies:
npm install

Start frontend:
npm start

Add your deployed contract address:

Inside src/utils/contract.js:

const contractAddress = "YOUR_CONTRACT_ADDRESS";

🧩 Customization Ideas

You can expand this boilerplate into:

Multi-winner raffle

Timed raffle

Admin dashboard

Entry limits

Randomness using Chainlink VRF

Winner history page

Perfect starting point for your own Web3 projects or freelance work.

📦 Buy Full Boilerplate (Gumroad)

You can buy the complete ready-to-use boilerplate here:
👉 https://chandanspark060.gumroad.com/l/pnjqrx

Includes:

Smart contract

Frontend

Deploy script

ABI

README

LICENSE

Clean & lightweight code

🔒 License

This project is licensed under the MIT License.

⭐ Support

Feel free to reach out if you want:

Custom features

Additional components

UI improvements

Deployment help
