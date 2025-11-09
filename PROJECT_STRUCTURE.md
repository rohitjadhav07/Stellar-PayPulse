# Project Structure Explained 📁

## Quick Answer

**Your main app:** `mobile/` folder  
**To run it:** `cd mobile && npx expo start --tunnel`

---

## Folder Breakdown

### 📱 `mobile/` - YOUR MAIN APP

This is the PayPulse Stellar mobile application you've been building.

```
mobile/
├── src/
│   ├── screens/              # App screens (Wallet, Send, Receive, etc.)
│   ├── services/             # Business logic
│   │   ├── StellarService.ts    # Stellar blockchain integration
│   │   ├── BluetoothService.ts  # BLE offline payments
│   │   ├── PaymentService.ts    # Payment orchestration
│   │   └── StorageService.ts    # Local storage
│   ├── components/           # UI components
│   └── config/              # Configuration
├── android/                  # Native Android modules (BLE)
├── App.tsx                   # Entry point
├── package.json              # Dependencies
└── start-tunnel.bat          # Quick start script
```

**Technologies:**
- React Native + Expo
- TypeScript
- Stellar SDK
- Bluetooth LE
- Native Android (Kotlin)

**To run:**
```bash
cd mobile
npm install
npx expo start --tunnel
```

---

### 🔧 `stellar-paypulse/` - SCAFFOLD STELLAR TEMPLATE

This is the Scaffold Stellar boilerplate/starter kit. It's optional and NOT your main app.

```
stellar-paypulse/
├── contracts/                # Example smart contracts (Soroban)
├── src/                      # Web frontend template (React)
├── packages/                 # Template packages
├── .env                      # Environment variables
└── README.md                 # Template documentation
```

**Purpose:**
- Shows you're using Scaffold Stellar framework
- Provides smart contract examples
- Demonstrates full-stack approach
- Optional for hackathon submission

**Do you need to run it?**
- ❌ No, not for the mobile app
- ✅ Yes, if you want to develop Soroban smart contracts

---

### 📄 `contracts/` - SMART CONTRACTS (OPTIONAL)

Additional smart contract examples.

```
contracts/
└── payment-program/          # Example payment contract
```

**Status:** Optional, not required for mobile app

---

### 📚 Documentation Files (Root)

```
├── README.md                 # Main project documentation
├── ARCHITECTURE.md           # Technical architecture
├── PAYPULSE_TOKEN_GUIDE.md  # Token creation guide
├── CONTRIBUTING.md           # Contribution guidelines
├── QUICKSTART.md             # Quick start for reviewers
├── SETUP_NEW_REPO.md        # GitHub setup guide
├── CHANGELOG.md              # Version history
├── PROJECT_STRUCTURE.md      # This file
└── LICENSE                   # MIT License
```

---

## What to Keep vs Remove

### ✅ Keep (Recommended)

**Essential:**
- `mobile/` - Your main app
- `README.md` - Project documentation
- `ARCHITECTURE.md` - Technical docs
- `LICENSE` - MIT License
- `.gitignore` - Git exclusions

**Recommended:**
- `stellar-paypulse/` - Shows Scaffold Stellar integration
- `PAYPULSE_TOKEN_GUIDE.md` - Token guide
- `CONTRIBUTING.md` - Contribution guidelines
- `QUICKSTART.md` - Quick start guide
- `CHANGELOG.md` - Version history

### ❌ Can Remove (Optional)

**If you want a minimal repo:**
- `stellar-paypulse/` - Not needed for mobile app
- `contracts/` - Not needed for mobile app
- `SETUP_NEW_REPO.md` - Only needed once
- `PROJECT_STRUCTURE.md` - This file (after reading)

---

## For Hackathon Judges

**What to run:**
```bash
# Clone the repo
git clone https://github.com/yourusername/paypulse-stellar.git

# Navigate to mobile app
cd paypulse-stellar/mobile

# Install and run
npm install
npx expo start --tunnel
```

**What to review:**
- `mobile/` - The actual app code
- `README.md` - Project overview
- `ARCHITECTURE.md` - Technical details
- `PAYPULSE_TOKEN_GUIDE.md` - Token implementation

---

## Common Confusion

### "Which folder do I run?"

**Answer:** `mobile/` folder

```bash
cd mobile
npx expo start --tunnel
```

### "What is stellar-paypulse?"

**Answer:** It's the Scaffold Stellar template (boilerplate). You don't need to run it for the mobile app.

### "Do I need both folders?"

**Answer:** 
- **Required:** `mobile/` (your app)
- **Optional:** `stellar-paypulse/` (shows Scaffold Stellar usage)

### "Can I delete stellar-paypulse?"

**Answer:** Yes, but keeping it shows you're using the Scaffold Stellar framework, which is good for the hackathon.

---

## Deployment

### Mobile App (Production)

```bash
cd mobile

# Build APK
eas build --platform android --profile production

# Or development build
eas build --platform android --profile development
```

### Smart Contracts (Optional)

```bash
cd stellar-paypulse

# Build contracts
stellar contract build

# Deploy to testnet
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/contract.wasm \
  --source YOUR_SECRET_KEY \
  --network testnet
```

---

## Summary

| Folder | Purpose | Required? | Run It? |
|--------|---------|-----------|---------|
| `mobile/` | Your main app | ✅ Yes | ✅ Yes |
| `stellar-paypulse/` | Scaffold template | ⚠️ Optional | ❌ No |
| `contracts/` | Smart contracts | ⚠️ Optional | ❌ No |
| Root docs | Documentation | ✅ Yes | ❌ No |

---

## Quick Commands

```bash
# Run your app
cd mobile && npx expo start --tunnel

# Build APK
cd mobile && eas build --platform android

# Install dependencies
cd mobile && npm install

# Check app status
cd mobile && npx expo doctor
```

---

**Your main app is in `mobile/` - that's all you need to run! 🚀**
