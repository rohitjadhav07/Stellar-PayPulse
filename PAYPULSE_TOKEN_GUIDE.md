# PAYPULSE Token Guide 🪙

## Overview

PAYPULSE is a custom token built on the Stellar blockchain. This guide explains how to create, distribute, and use custom tokens in the PayPulse app.

---

## What are Stellar Tokens?

Stellar allows anyone to create custom assets (tokens) on-chain:

✅ **Easy to Create** - No smart contract coding required  
✅ **Low Cost** - ~$0.0001 per transaction  
✅ **Fast** - 3-5 second confirmations  
✅ **Secure** - Trustlines required (opt-in model)  
✅ **Flexible** - Limited or unlimited supply

---

## Token Architecture

```
┌─────────────────┐
│  Issuer Account │  Creates and mints tokens
└────────┬────────┘
         │
         ├──> User A (establishes trustline)
         ├──> User B (establishes trustline)
         └──> User C (establishes trustline)
```

---

## Creating PAYPULSE Token

### 1. Create Issuer Account

```typescript
import { Keypair, Server, TransactionBuilder, Operation, Asset } from '@stellar/stellar-sdk';

// Generate issuer keypair
const issuer = Keypair.random();
console.log('Issuer Public:', issuer.publicKey());
console.log('Issuer Secret:', issuer.secret()); // KEEP SECRET!

// Fund issuer account (testnet)
const server = new Server('https://horizon-testnet.stellar.org');
await fetch(`https://friendbot.stellar.org?addr=${issuer.publicKey()}`);
```

### 2. Define Token

```typescript
// Create PAYPULSE asset
const PAYPULSE = new Asset('PAYPULSE', issuer.publicKey());
```

### 3. User Establishes Trustline

Before receiving PAYPULSE tokens, users must trust the issuer:

```typescript
// User's account
const user = Keypair.random();
await fetch(`https://friendbot.stellar.org?addr=${user.publicKey()}`);

// Load user account
const account = await server.loadAccount(user.publicKey());

// Create trustline transaction
const transaction = new TransactionBuilder(account, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.changeTrust({
    asset: PAYPULSE,
    limit: '10000' // Optional: max tokens user can hold
  }))
  .setTimeout(30)
  .build();

// Sign and submit
transaction.sign(user);
await server.submitTransaction(transaction);

console.log('✅ Trustline established!');
```

### 4. Mint (Issue) Tokens

```typescript
// Load issuer account
const issuerAccount = await server.loadAccount(issuer.publicKey());

// Create payment transaction
const mintTransaction = new TransactionBuilder(issuerAccount, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.payment({
    destination: user.publicKey(),
    asset: PAYPULSE,
    amount: '1000' // Mint 1000 PAYPULSE tokens
  }))
  .setTimeout(30)
  .build();

// Sign and submit
mintTransaction.sign(issuer);
await server.submitTransaction(mintTransaction);

console.log('✅ Minted 1000 PAYPULSE tokens!');
```

### 5. Send Tokens Between Users

```typescript
// User sends PAYPULSE to another user
const senderAccount = await server.loadAccount(user.publicKey());

const sendTransaction = new TransactionBuilder(senderAccount, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.payment({
    destination: recipientPublicKey,
    asset: PAYPULSE,
    amount: '100'
  }))
  .addMemo(Memo.text('Payment for coffee'))
  .setTimeout(30)
  .build();

sendTransaction.sign(user);
await server.submitTransaction(sendTransaction);
```

### 6. Check Token Balance

```typescript
// Get account balances
const account = await server.loadAccount(user.publicKey());

// Find PAYPULSE balance
const paypulseBalance = account.balances.find(
  balance => 
    balance.asset_code === 'PAYPULSE' && 
    balance.asset_issuer === issuer.publicKey()
);

console.log('PAYPULSE Balance:', paypulseBalance?.balance || '0');
```

---

## Token Configuration

### In PayPulse App

Update `mobile/src/config/token.ts`:

```typescript
export const PAYPULSE_TOKEN = {
  code: 'PAYPULSE',
  issuer: 'GXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX', // Your issuer public key
  name: 'PayPulse Token',
  decimals: 7,
  image: 'https://example.com/paypulse-logo.png'
};
```

---

## Token Economics

### Supply Management

**Unlimited Supply:**
```typescript
// Just keep minting tokens as needed
```

**Limited Supply:**
```typescript
// After minting desired amount, lock the issuer account
const lockTransaction = new TransactionBuilder(issuerAccount, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.setOptions({
    masterWeight: 0 // Lock account (can't mint more)
  }))
  .setTimeout(30)
  .build();

lockTransaction.sign(issuer);
await server.submitTransaction(lockTransaction);

console.log('✅ Token supply locked!');
```

---

## Security Best Practices

### 1. Secure Issuer Keys
```typescript
// Store issuer secret key securely
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync('issuer_secret', issuer.secret());
```

### 2. Multi-Signature Issuer
```typescript
// Require multiple signatures to mint tokens
const lockTransaction = new TransactionBuilder(issuerAccount, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.setOptions({
    signer: {
      ed25519PublicKey: signer2.publicKey(),
      weight: 1
    },
    lowThreshold: 2,
    medThreshold: 2,
    highThreshold: 2
  }))
  .setTimeout(30)
  .build();
```

### 3. Freeze Assets (Emergency)
```typescript
// Enable authorization required flag
const authTransaction = new TransactionBuilder(issuerAccount, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.setOptions({
    setFlags: AuthRequiredFlag | AuthRevocableFlag
  }))
  .setTimeout(30)
  .build();

// Freeze specific account
const freezeTransaction = new TransactionBuilder(issuerAccount, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET
})
  .addOperation(Operation.setTrustLineFlags({
    trustor: userPublicKey,
    asset: PAYPULSE,
    flags: {
      authorized: false
    }
  }))
  .setTimeout(30)
  .build();
```

---

## Testing

### Testnet Faucet
Get free testnet XLM: https://laboratory.stellar.org/#account-creator?network=test

### Stellar Laboratory
Test transactions: https://laboratory.stellar.org/

### Stellar Expert
View token details: https://stellar.expert/explorer/testnet

---

## Production Checklist

Before launching on mainnet:

- [ ] Secure issuer keys (hardware wallet recommended)
- [ ] Set up multi-signature if needed
- [ ] Decide on token supply (limited vs unlimited)
- [ ] Create token metadata (stellar.toml)
- [ ] Test thoroughly on testnet
- [ ] Audit smart contracts (if any)
- [ ] Set up monitoring and alerts
- [ ] Prepare distribution plan
- [ ] Create documentation for users

---

## Useful Resources

- **Stellar Assets Guide**: https://developers.stellar.org/docs/issuing-assets
- **Soroban Contracts**: https://soroban.stellar.org/docs
- **Stellar Laboratory**: https://laboratory.stellar.org
- **Stellar Expert**: https://stellar.expert
- **Stellar SDK Docs**: https://stellar.github.io/js-stellar-sdk/

---

**Happy token building! 🚀**
