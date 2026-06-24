# DreamPlay Founder Sprint V5 Relayer Setup

This build changes credit activation for email/Magic users:

- Magic still creates/signs the user wallet.
- The user signs a no-gas activation confirmation.
- A Netlify Function relays the transaction to Marketplace V5.
- The user does not need POL gas.

## 1. Deploy Marketplace V5

Open `contracts/DreamPlayFounderSprintMarketplaceV5_Relayer.sol` in Remix and deploy on Polygon.

## 2. Authorize V5 in DreamPlayCreditsV2

On DreamPlayCreditsV2:

`0x6bbF8D50c60e77874323A49cA297019b3F6879e0`

Call:

```text
setAuthorizedSpender(V5_MARKETPLACE_ADDRESS, true)
```

## 3. Set relayer wallet in V5

Create a dedicated relayer wallet, fund it with POL, then call on V5:

```text
setRelayer(RELAYER_WALLET_ADDRESS)
```

## 4. Netlify environment variables

Set these in Netlify Site Settings > Environment Variables:

```text
MARKETPLACE_V5_ADDRESS=0xYourDeployedV5
RELAYER_PRIVATE_KEY=private key for the dedicated relayer wallet
POLYGON_RPC_URL=https://polygon-mainnet.infura.io/v3/YOUR_INFURA_KEY
```

Never put `RELAYER_PRIVATE_KEY` in `index.html`.

## 5. Deploy ZIP to Netlify

Netlify will install `ethers` from `package.json` for the serverless functions.

## 6. Test

1. Sign in with Magic email.
2. Confirm credits display.
3. Click Activate With Credits.
4. User signs confirmation.
5. Netlify relayer submits transaction.
6. Credits drop and House/Builder entitlement increases.
