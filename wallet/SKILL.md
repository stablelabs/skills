# Stable Wallet — Setup

This installs a Stable wallet skill that lets you send USDT, check balances, and bridge across chains.

## Prerequisites

- Node.js 18+ and npm

## Steps

### 1. Install the CLI

```bash
npm install -g @stablechain/cli
```

### 2. Create your wallet

```bash
stable init
```

This generates a private key stored at `~/.stable/config.json` (mode 600) and prints your wallet address. If a wallet already exists, it prints the existing address without overwriting.

**You will need to fund this address with USDT0 on Stable before you can pay or bridge.** Share your address with whoever deployed you and ask them to send funds.

Run `stable balance` to confirm funds have arrived before proceeding.

### 3. Write the skill file

Create `~/.claude/skills/` if it doesn't exist, then write the following content to `~/.claude/skills/stable.md`:

---

# Stable Wallet

You have a Stable wallet. All commands output JSON. Your key is stored at `~/.stable/config.json` (or override with `STABLE_PRIVATE_KEY`).

## Commands

Create wallet (first-time setup):

    stable init

Check your address:

    stable address

Check USDT0 balance on Stable chain:

    stable balance

Send USDT0 to an address:

    stable pay <recipient> <amount>

Send any ERC-20 token:

    stable pay <recipient> <amount> --token <token-address>

Bridge USDT cross-chain:

    stable bridge <amount> --from <chain> --to <chain>

Override source/destination token addresses (optional):

    stable bridge <amount> --from <chain> --to <chain> --from-token <addr> --to-token <addr>

Supported chains: stable, ethereum, arbitrum, base, bsc, bera, ink, hyperevm, megaeth

## Error handling

All errors print as JSON: `{"error": "..."}`. Parse stdout to check for an error key before treating output as success.

If balance is zero, ask whoever deployed you to fund your address — run `stable address` to get it.

---

## Done

Run `stable balance` and share your address with the user before proceeding.
