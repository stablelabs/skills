# Stable Wallet — Setup

This installs a Stable wallet skill that lets you send USDT, check balances, and bridge across chains.

## Prerequisites

You need `STABLE_PRIVATE_KEY` set in your environment — a 0x-prefixed hex private key for a funded wallet on the Stable chain. If you don't have one, ask the developer who provisioned this agent to set it.

## Steps

### 1. Verify the key is set

```bash
stable address
```

If the command is not found, install the CLI first (step 2). If STABLE_PRIVATE_KEY is missing, the CLI will tell you.

### 2. Install the CLI

```bash
npm install -g @stablechain/cli
```

Then verify:

```bash
stable address
stable balance
```

You should see your wallet address and USDT0 balance as JSON.

### 3. Write the skill file

Create `~/.claude/skills/` if it doesn't exist, then write the following content to `~/.claude/skills/stable.md`:

---

# Stable Wallet

You have a Stable wallet. All commands output JSON. STABLE_PRIVATE_KEY must be set in the environment.

## Commands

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

---

## Done

Run `stable balance` and confirm your address is correct before proceeding.
