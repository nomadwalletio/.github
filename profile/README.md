![Nomad Wallet. Your Bitcoin. Your node. Your legacy.](https://raw.githubusercontent.com/nomadwallet-io/.github/main/profile/home.webp)

**Nomad Wallet** connects your Android phone to your own Bitcoin node. Pair it with **Nomad Server** at home, then check payments on the go. Encrypted messages travel over Nostr, so you don’t need to open a port on your router.

## One wallet, three modes

- **Scout** watches addresses and balances without keeping spending keys on your phone.
- **Signer** lets you sign on your phone, use a hardware wallet or coordinate a multisig wallet.
- **Inheritance** lets you leave bitcoin to an heir without sharing your recovery words.

## How inheritance works

Choose your coins, your heir’s address, a check-in deadline and a recovery period. You sign the transactions in advance. Nomad Server stores them at home, and your signing keys stay with you.

Each time you open Nomad Wallet and connect to your server, the check-in timer resets. If the deadline passes, the server broadcasts the first transaction. Its first confirmation starts the recovery period, measured in Bitcoin blocks.

You can now return the coins to your wallet. Once the delay ends, the server can broadcast the payment to your heir. A check-in alone can’t stop it. Your return must confirm first.

> **In development.** Nomad Wallet has not been independently audited. Use test coins only.
