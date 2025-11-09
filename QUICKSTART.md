# Quick Start Guide ⚡

Get PayPulse Stellar running in 5 minutes!

---

## For Judges & Reviewers

### Option 1: Download APK (Fastest)

1. **Download APK**: [Link to APK](#)
2. **Install** on Android device
3. **Open app** and create account
4. **Get testnet XLM**: Copy your address → Visit [Stellar Friendbot](https://laboratory.stellar.org/#account-creator?network=test)
5. **Start testing!**

### Option 2: Run from Source

```bash
# Clone repository
git clone https://github.com/yourusername/paypulse-stellar.git

# IMPORTANT: Navigate to mobile folder (this is the main app!)
cd paypulse-stellar/mobile

# Install dependencies
npm install

# Start development server
npx expo start --tunnel

# Scan QR code with Expo Go app
```

**Note:** The `stellar-paypulse/` folder is the Scaffold Stellar template (optional). Your main app is in `mobile/`.

---

## Testing Features

### 1. Wallet Creation ✅
- Open app
- Enter name, email, phone
- Wallet automatically created
- View your Stellar address

### 2. Get Testnet XLM 💰
- Tap "Receive" on home screen
- Copy your address
- Visit https://laboratory.stellar.org/#account-creator?network=test
- Paste address and get free XLM
- Balance updates automatically

### 3. Send Online Payment 📤
- Tap "Send" on home screen
- Enter recipient address (or scan QR)
- Enter amount
- Confirm transaction
- See confirmation in 3-5 seconds

### 4. Offline Payment (Bluetooth) ⚡
**Requirements**: 2 Android devices with app installed

- **Device A**: Bluetooth → Receive tab
- **Device B**: Bluetooth → Send tab → Scan for devices
- **Device B**: Select Device A
- **Device B**: Enter amount and send
- Transaction queued for sync
- When online, auto-syncs to blockchain

### 5. Transaction History 📜
- Tap "History" on home screen
- View all transactions
- Filter by status (All/Pending/Completed)
- Tap transaction for details

### 6. PAYPULSE Token 🪙
- See [PAYPULSE_TOKEN_GUIDE.md](PAYPULSE_TOKEN_GUIDE.md)
- Establish trustline
- Receive PAYPULSE tokens
- Send PAYPULSE to others

---

## Test Accounts

### Issuer Account (PAYPULSE Token)
```
Public: GXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
(Secret key not shared for security)
```

### Test Recipient
```
Public: GXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

---

## Common Issues

### "Insufficient Balance"
- Get more testnet XLM from Friendbot
- Minimum 1 XLM required for account

### "Transaction Failed"
- Check internet connection
- Verify recipient address is valid
- Ensure sufficient balance

### "Bluetooth Not Working"
- Enable Bluetooth on both devices
- Grant location permissions (required for BLE on Android)
- Ensure both devices have app installed

### "Tunnel Connection Timeout"
- Use LAN mode instead: `npx expo start --lan`
- Or download APK directly

---

## Architecture Overview

```
┌─────────────────────────────────────────┐
│         React Native Mobile App         │
│                                         │
│  ┌─────────┐  ┌──────────┐  ┌────────┐│
│  │ Wallet  │  │  Send    │  │ History││
│  │ Screen  │  │  Screen  │  │ Screen ││
│  └────┬────┘  └────┬─────┘  └────┬───┘│
│       │            │              │    │
│  ┌────┴────────────┴──────────────┴───┐│
│  │         Services Layer              ││
│  │  - StellarService                   ││
│  │  - BluetoothService                 ││
│  │  - PaymentService                   ││
│  │  - StorageService                   ││
│  └────┬────────────┬──────────────┬───┘│
└───────┼────────────┼──────────────┼────┘
        │            │              │
   ┌────┴────┐  ┌───┴────┐    ┌───┴────┐
   │ Stellar │  │  BLE   │    │ Secure │
   │ Horizon │  │ Device │    │ Storage│
   └─────────┘  └────────┘    └────────┘
```

---

## Key Technologies

- **Stellar SDK** - Blockchain integration
- **React Native** - Cross-platform mobile
- **Expo** - Development tooling
- **Bluetooth LE** - Offline payments
- **Ed25519** - Cryptographic signatures
- **SecureStore** - Encrypted storage

---

## Demo Scenarios

### Scenario 1: Online Payment
1. User A sends 10 XLM to User B
2. Transaction submitted to Stellar
3. Confirmed in 3-5 seconds
4. Both users see updated balances

### Scenario 2: Offline Payment
1. User A and B are offline (airplane mode)
2. User A scans for User B via Bluetooth
3. User A sends 5 XLM to User B
4. Transaction signed and transmitted via BLE
5. Both users go online
6. Transaction auto-syncs to blockchain
7. Balances updated

### Scenario 3: Token Payment
1. User establishes trustline to PAYPULSE
2. Issuer mints 1000 PAYPULSE to User
3. User sends 100 PAYPULSE to another user
4. Transaction confirmed on Stellar

---

## Performance Metrics

- **Transaction Speed**: 3-5 seconds (online)
- **Transaction Cost**: ~$0.0001 (Stellar fee)
- **Offline Sync**: Automatic when online
- **App Size**: ~50MB
- **Startup Time**: <2 seconds

---

## Security Features

✅ **Ed25519 Signatures** - Industry standard  
✅ **Encrypted Storage** - Private keys never exposed  
✅ **Biometric Auth** - Fingerprint/Face ID  
✅ **Trustlines** - Opt-in token acceptance  
✅ **No Cloud Storage** - Keys stay on device

---

## Documentation

- **README.md** - Complete project overview
- **ARCHITECTURE.md** - Technical architecture
- **PAYPULSE_TOKEN_GUIDE.md** - Token creation guide
- **CONTRIBUTING.md** - Contribution guidelines

---

## Support

- **GitHub Issues**: Report bugs or request features
- **Telegram**: [t.me/+82qRcx_v63UxN2Ux](https://t.me/+82qRcx_v63UxN2Ux)
- **Email**: your-email@example.com

---

## Next Steps

1. **Test the app** - Try all features
2. **Read documentation** - Understand architecture
3. **Check code** - Review implementation
4. **Provide feedback** - Share your thoughts

---

**Enjoy testing PayPulse Stellar! 🚀**
