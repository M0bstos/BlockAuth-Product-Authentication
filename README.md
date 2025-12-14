<div align="center">

# 🔐 BlockAuth - Blockchain Product Authentication

### Secure Product Verification System with Steganography & Smart Contracts

*Combat counterfeit products using blockchain technology, steganography, and AI-generated product stickers*

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Solidity](https://img.shields.io/badge/Solidity-^0.8.12-363636?logo=solidity)](contracts/)
[![Node](https://img.shields.io/badge/Node-v15.8.0+-339933?logo=node.js)](package.json)
[![Truffle](https://img.shields.io/badge/Truffle-v5.6.7-5E464D?logo=ethereum)](truffle-config.js)

---

### Project History

This project is a comprehensive modernization of the [original Fake Product Identification system](https://github.com/A4ANK/Fake-Product-Identification) by A4ANK. The original implementation provided a foundational blockchain-based authentication concept. This updated version, reimagined by **Harsh Nanda**, introduces significant enhancements including:

- Complete UI/UX redesign with modern, responsive interface
- Advanced LSB steganography for secure data embedding
- Google Gemini AI integration for intelligent sticker generation
- Enhanced smart contract architecture with improved security
- Streamlined verification workflows replacing traditional QR-only approaches

The modernization builds upon the solid foundation of the original project while addressing user experience and expanding authentication capabilities for contemporary supply chain needs.

---

</div>

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Usage Guide](#-usage-guide)
- [Smart Contract Details](#-smart-contract-details)
- [Steganography Implementation](#-steganography-implementation)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**BlockAuth** is a decentralized product authentication system that leverages Ethereum blockchain technology to create an immutable record of product ownership and authenticity. The system uses smart contracts to track products through the supply chain from manufacturer to consumer, combined with advanced LSB steganography and AI-generated product stickers for enhanced security.

### The Problem
Counterfeit products cost businesses billions of dollars annually and put consumers at risk. Traditional authentication methods are easily forged and lack transparency.

### The Solution
BlockAuth creates an immutable blockchain record for each product with:
- Unique serial numbers registered on the blockchain
- Transfer of ownership tracked through smart contracts
- AI-generated product stickers with embedded authentication data using steganography
- Real-time product verification through serial numbers and image-based authentication
- Complete product history and provenance tracking

---

## ✨ Key Features

### 🏭 **Manufacturer Portal**
- Register products on blockchain with unique identifiers
- Generate AI-powered product stickers using Google Gemini AI
- Embed authentication data into sticker images using LSB steganography
- Add and manage authorized sellers
- Transfer products to verified sellers
- View complete product inventory and distribution

### 🏪 **Seller Portal**
- Register as authorized seller in the blockchain network
- Receive products from manufacturers
- Sell authenticated products to consumers
- Track inventory and sales history
- View seller network and reputation

### 👤 **Consumer Portal**
- Verify product authenticity instantly via serial number
- Scan QR codes for quick verification
- Upload product sticker images for steganography-based verification
- View complete purchase history on blockchain
- Check product provenance and ownership chain
- Detect counterfeit products immediately

### 🔒 **Security Features**
- **Immutable Records**: All transactions stored permanently on blockchain
- **LSB Steganography**: Hidden authentication data in product stickers
- **HMAC Authentication**: Cryptographic signatures verify data integrity
- **Smart Contract Validation**: Automated verification through Solidity contracts
- **Decentralized Storage**: No single point of failure
- **Metamask Integration**: Secure wallet-based authentication

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (Web3 DApp)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Manufacturer │  │    Seller    │  │   Consumer   │           │
│  │   Portal     │  │   Portal     │  │    Portal    │           │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘           │
│         │                  │                  │                 │
│         └──────────────────┴──────────────────┘                 │
│                            │                                    │
└────────────────────────────┼────────────────────────────────────┘
                             │
                    ┌────────▼─────────┐
                    │   Web3.js API    │
                    │  (Blockchain I/O) │
                    └────────┬─────────┘
                             │
┌────────────────────────────┼──────────────────────────────────────┐
│                   Ethereum Blockchain Layer                       │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐      │
│  │          Smart Contract: product.sol                    │      │
│  │  ┌───────────────┐  ┌──────────────┐  ┌─────────────┐   │      │
│  │  │ Product       │  │ Seller       │  │ Transfer    │   │      │
│  │  │ Registration  │  │ Management   │  │ Functions   │   │      │
│  │  └───────────────┘  └──────────────┘  └─────────────┘   │      │
│  └─────────────────────────────────────────────────────────┘      │
│                                                                   │
│         ┌──────────────────────────────────────┐                  │
│         │  Ganache Local Blockchain Network     │                 │
│         │  (Development) / Ethereum Mainnet     │                 │
│         └──────────────────────────────────────┘                  │
└───────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│                    Steganography Layer                            │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐   │
│  │  Gemini AI API   │  │ LSB Steganography│  │ HMAC Signature │   │
│  │ Sticker Generator│  │  Encode/Decode   │  │  Verification  │   │
│  └──────────────────┘  └──────────────────┘  └────────────────┘   │
└───────────────────────────────────────────────────────────────────┘
```

<div align="center">

![System Architecture](docs/images/system-architecture-diagram.png)

*Complete system architecture showing frontend, blockchain, and steganography layers*

</div>

### Workflow

1. **Product Registration**: Manufacturer registers product with unique serial number on blockchain
2. **Sticker Generation**: AI generates unique product sticker with embedded authentication data
3. **Steganography Encoding**: Serial number and HMAC signature hidden in sticker image
4. **Product Distribution**: Blockchain tracks transfer from manufacturer → seller → consumer
5. **Verification**: Consumer scans/uploads sticker; system extracts hidden data and verifies on blockchain
6. **Authentication**: Smart contract confirms authenticity and ownership history

<div align="center">

![Blockchain Sequence Diagram](docs/images/blockchain-sequence-diagram.png)

*Detailed sequence diagram showing product lifecycle from registration to verification*

</div>

---

## 🛠 Technology Stack

### **Blockchain & Smart Contracts**
- **Solidity** `^0.8.12` - Smart contract development
- **Truffle** `v5.6.7` - Development framework and testing suite
- **Ganache** `v7.5.0` - Local blockchain for development
- **Web3.js** `v1.7.4` - Blockchain interaction library

### **Frontend**
- **HTML5/CSS3** - Modern responsive UI
- **JavaScript (ES6+)** - Client-side logic
- **Bootstrap** - UI framework
- **jQuery** - DOM manipulation
- **html5-qrcode** - QR code scanning

### **Backend & APIs**
- **Node.js** `v15.8.0+` - JavaScript runtime
- **Express** - API server framework
- **Google Gemini AI** - AI-powered sticker generation
- **Gemini 2.5 Flash Image** - Image generation model

### **Security & Cryptography**
- **SteganoJS** - LSB steganography library
- **Web Crypto API** - HMAC-SHA256 signature generation
- **MetaMask** - Ethereum wallet integration

### **Development Tools**
- **lite-server** - Local development server
- **npm** `7.5.1+` - Package management
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | v15.8.0+ | JavaScript runtime |
| **npm** | 7.5.1+ | Package manager |
| **Truffle** | v5.6.7+ | Smart contract framework |
| **Ganache** | v7.5.0+ | Local blockchain |
| **MetaMask** | Latest | Browser wallet extension |
| **Chrome/Edge** | Latest | Chromium-based browser |

### Additional Requirements

- **MetaMask Extension**: [Install from Chrome Web Store](https://metamask.io/)
- **Ganache Desktop/CLI**: [Download from Truffle Suite](https://trufflesuite.com/ganache/)
- **Google Gemini API Key** (Optional): For AI sticker generation

---

## 🚀 Installation & Setup

### **Step 1: Clone the Repository**

```bash
git clone https://github.com/yourusername/Fake-Product-Identification.git
cd Fake-Product-Identification-master
```

### **Step 2: Install Dependencies**

```bash
npm install
```

This installs all required packages:
- Truffle contracts and Web3.js
- Express server and CORS
- Steganography libraries
- Development server (lite-server)

### **Step 3: Setup Ganache Local Blockchain**

1. **Open Ganache** (desktop application)
2. **Create New Workspace**:
   - Click "New Workspace"
   - Name it (e.g., "BlockAuth")
3. **Configure Workspace**:
   - Add Project: Select `truffle-config.js` from project folder
   - Server Settings:
     - Hostname: `127.0.0.1`
     - Port: `7545`
     - Network ID: `5777`
   - Click "Save Workspace"

### **Step 4: Compile Smart Contracts**

```bash
truffle compile
```

This compiles the Solidity contracts in `contracts/` directory and generates JSON artifacts in `build/contracts/`.

### **Step 5: Deploy Smart Contracts**

```bash
truffle migrate
```

This deploys the smart contracts to your local Ganache blockchain. Note the deployed contract address shown in the output.

### **Step 6: Configure MetaMask**

1. **Install MetaMask** browser extension if not already installed
2. **Add Local Network**:
   - Open MetaMask → Networks → Add Network (manually)
   - **Network Name**: Ganache Local
   - **RPC URL**: `http://127.0.0.1:7545`
   - **Chain ID**: `5777` (or `1337` depending on Ganache config)
   - **Currency Symbol**: ETH
3. **Import Account**:
   - In Ganache, copy a private key from any account
   - MetaMask → Import Account → Paste private key

<div align="center">

![MetaMask Configuration](docs/images/metamask-test-account.png)

*MetaMask configured with Ganache test account*

</div>

### **Step 7: Configure Environment Variables (Optional)**

For AI sticker generation, create a `.env` file:

```bash
GEMINI_API_KEY=your_google_gemini_api_key_here
```

Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey).

### **Step 8: Start the Application**

**Terminal 1 - Start Web Interface**:
```bash
npm run dev
```
This starts lite-server on `http://localhost:3000`

**Terminal 2 - Start Gemini API Server** (if using AI stickers):
```bash
npm run api
```
This starts the API server on `http://localhost:3002`

### **Step 9: Connect MetaMask**

1. Open `http://localhost:3000` in your browser
2. MetaMask will prompt to connect
3. Select your imported Ganache account
4. Approve the connection

🎉 **You're ready to use BlockAuth!**

<div align="center">

![Initial Dashboard](docs/images/initial-dashboard.png)

*BlockAuth landing page with role-based access portals*

</div>

---

## 📖 Usage Guide

### **For Manufacturers**

1. **Navigate to Manufacturer Portal**
   - Click "Manufacturer" in navigation menu

2. **Add New Product**
   - Click "Add Product" card
   - Fill in details:
     - Manufacturer ID (e.g., `MANU001`)
     - Product Name (e.g., `Premium Headphones`)
     - Serial Number (e.g., `SN12345`)
     - Brand (e.g., `AudioTech`)
     - Price (in Wei or Ether)
   - Click "Generate Sticker" (AI-powered with Gemini)
   - Click "Register Product" to add to blockchain

<div align="center">

![Sticker Generation UI](docs/images/sticker-generation-ui.png)

*AI-powered product sticker generation interface*

</div>

3. **Sell to Seller**
   - Click "Sell to Seller" card
   - Enter product serial number
   - Enter authorized seller code
   - Confirm transaction in MetaMask

4. **View Products**
   - See all registered products
   - Check product status (Available/Sold)

<div align="center">

![Product Sticker Example](docs/images/product-sticker.png)

*AI-generated product sticker with embedded steganographic data*

</div>

### **For Sellers**

1. **Register as Seller**
   - Navigate to Seller Portal
   - Click "Register Seller"
   - Provide seller details
   - Submit registration

2. **Receive Products**
   - Products automatically appear when manufacturer transfers to your seller code

3. **Sell to Consumer**
   - Click "Sell Product"
   - Enter product serial number
   - Enter consumer code
   - Confirm blockchain transaction

### **For Consumers**

1. **Verify Product by Serial Number**
   - Navigate to Consumer Portal
   - Click "Verify Product"
   - Enter serial number and consumer code
   - Click "Verify Product Authenticity"
   - System shows: ✅ Genuine or ❌ Counterfeit

2. **Verify Product by Sticker Image**
   - Click "Verify Product Sticker"
   - Upload product sticker image (PNG)
   - System extracts hidden data using steganography
   - Verifies HMAC signature
   - Checks blockchain for authenticity

<div align="center">

![Sticker Authentication UI](docs/images/sticker-authentication-ui.png)

*Upload and verify product sticker using steganography*

</div>

<div align="center">

![Product Verification Success](docs/images/product-genuinity-confirmation-ui.png)

*Successful product authenticity verification with blockchain confirmation*

</div>

3. **View Purchase History**
   - Click "Purchase History"
   - Enter consumer code
   - View all purchased products with full provenance

---

## 📜 Smart Contract Details

### **Contract: `product.sol`**

Located in `contracts/product.sol`, this Solidity contract manages the entire product lifecycle.

#### **Key Data Structures**

```solidity
struct seller {
    uint256 sellerId;
    bytes32 sellerName;
    bytes32 sellerBrand;
    bytes32 sellerCode;
    uint256 sellerNum;
    bytes32 sellerManager;
    bytes32 sellerAddress;
}

struct productItem {
    uint256 productId;
    bytes32 productSN;
    bytes32 productName;
    bytes32 productBrand;
    uint256 productPrice;
    bytes32 productStatus;
}
```

#### **Main Functions**

| Function | Description | Access |
|----------|-------------|--------|
| `addSeller()` | Register new authorized seller | Manufacturer |
| `addProduct()` | Register new product on blockchain | Manufacturer |
| `viewProductItems()` | Query all registered products | Public |
| `viewSellers()` | List all authorized sellers | Public |
| `manufacturerSellProduct()` | Transfer product to seller | Manufacturer |
| `sellerSellProduct()` | Transfer product to consumer | Seller |
| `queryProductsList()` | Get products owned by seller | Seller |

#### **Mappings**

- `productMap`: Serial Number → Product ID
- `productsManufactured`: Serial Number → Manufacturer ID
- `productsForSale`: Serial Number → Seller Code
- `productsSold`: Serial Number → Consumer Code
- `productsWithSeller`: Seller Code → Product List
- `productsWithConsumer`: Consumer Code → Product List

---

## 🎨 Steganography Implementation

### **LSB (Least Significant Bit) Steganography**

BlockAuth uses LSB steganography to hide authentication data within AI-generated product sticker images.

<div align="center">

![Steganography Pipeline](docs/images/stego-pipeline-diagram.png)

*Complete steganography pipeline: encoding authentication data into stickers and verification workflow*

</div>

#### **How It Works**

1. **Data Encoding**:
   ```javascript
   const productData = {
       serialNumber: "SN12345",
       brand: "AudioTech",
       productName: "Headphones",
       timestamp: "2025-12-14T..."
   };
   
   const signature = await generateHMAC(serialNumber, SECRET_KEY);
   const embeddedData = JSON.stringify({...productData, signature});
   
   // Encode into image using LSB
   const stegoImage = await steganojs.encode(originalImage, embeddedData);
   ```

2. **Data Extraction**:
   ```javascript
   // Decode from uploaded image
   const hiddenData = await steganojs.decode(uploadedImage);
   const {serialNumber, signature} = JSON.parse(hiddenData);
   
   // Verify HMAC signature
   const isValid = await verifyHMAC(serialNumber, signature, SECRET_KEY);
   ```

#### **Security Features**

- **HMAC-SHA256**: Cryptographic signature prevents tampering
- **Secret Key**: `BLOCKAUTH_MANUFACTURER_KEY_2025` (change for production)
- **PNG Format**: Lossless compression preserves hidden data
- **512x512 Resolution**: Sufficient capacity for authentication data

#### **Implementation Files**

- `src/js/steganography-helper.js` - Main steganography module
- `gemini-api-server.mjs` - AI sticker generation with Gemini
- `prompts.yaml` - AI prompt configuration

---

## 📁 Project Structure

```
Fake-Product-Identification-master/
├── contracts/                    # Solidity smart contracts
│   ├── product.sol              # Main product authentication contract
│   └── Migrations.sol           # Truffle migrations contract
│
├── migrations/                   # Deployment scripts
│   ├── 1_initial_migration.js
│   └── 2_deploy_contract.js
│
├── build/                        # Compiled contract artifacts
│   └── contracts/
│       ├── product.json         # ABI and bytecode
│       └── Migrations.json
│
├── src/                          # Frontend application
│   ├── index.html               # Landing page
│   ├── manufacturer.html        # Manufacturer dashboard
│   ├── seller.html              # Seller dashboard
│   ├── consumer.html            # Consumer verification portal
│   │
│   ├── js/                      # JavaScript modules
│   │   ├── productApp.js        # Product management logic
│   │   ├── sellerApp.js         # Seller operations
│   │   ├── verifyProduct.js     # Product verification
│   │   ├── steganography-helper.js  # LSB steganography
│   │   ├── consumerPurchaseHistory.js
│   │   ├── sellProductManufacturer.js
│   │   ├── sellProductSeller.js
│   │   ├── toastHelper.js       # UI notifications
│   │   ├── web3.min.js          # Web3 library
│   │   └── truffle-contract.js  # Truffle contract abstraction
│   │
│   └── css/                     # Stylesheets
│       ├── modern-style.css     # Main UI styles
│       ├── bootstrap.min.css
│       └── qr_code_box.css
│
├── gemini-api-server.mjs        # Express API for Gemini AI
├── prompts.yaml                 # AI prompt templates
├── truffle-config.js            # Truffle configuration
├── bs-config.json               # lite-server configuration
├── package.json                 # Node dependencies
└── README.md                    # This file
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Commit changes: `git commit -m 'Add YourFeature'`
4. Push to branch: `git push origin feature/YourFeature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

### Original Project
- **A4ANK** - Original [Fake Product Identification](https://github.com/A4ANK/Fake-Product-Identification) concept and implementation

### Modernization & Enhancements
- **Harsh Nanda** - Complete system redesign, UI/UX overhaul, steganography integration, and AI-powered features

### Technologies & Frameworks
- **Truffle Suite** - Ethereum development framework
- **Google Gemini AI** - AI-powered sticker generation
- **SteganoJS** - Steganography library
- **MetaMask** - Web3 wallet provider
- **OpenZeppelin** - Smart contract security standards

---

<div align="center">

[Report Bug](../../issues) · [Request Feature](../../issues) · [Documentation](../../wiki)

</div>
