# Basis

- **App**: https://Difdaza.github.io/Basis/

Displayed-rate integrity on [GenLayer](https://genlayer.com). An operator puts a market under monitoring and posts a bond; LLM-validators compare the advertised rate against a live basket of peer protocols and slash manipulated rates.

## How it works

1. An operator **registers a market** (DefiLlama slug) under monitoring, posting an integrity bond and the advertised rate in basis points.
2. Anyone can **flag** a monitored market as anomalous.
3. **Adjudication** runs on GenLayer: each validator fetches the target plus two canonical peer protocols (aave-v3, compound-v3) from DefiLlama, infers a peer-median reference rate, and computes the deviation. Validators agree on the verdict tier (`CLEAN` / `SUSPECT` / `MANIPULATED`), so heterogeneous models reading live data still reach consensus.
4. **Reputation update** slashes the bond on a manipulated or suspect rate (funds to the slash pool), refunds the rest, and records operator demerits.

## Architecture

```
backend/lending-rate.py   GenLayer Intelligent Contract (Python, runs on the GenVM)
frontend/                 React + Vite + TypeScript dashboard (genlayer-js)
```

Peer comparison means manipulation is judged against what economically comparable protocols are quoting, not against a hard-coded number. Protocol slugs are sanitized before any URL is built.

## Live deployment

- **Network**: GenLayer Studionet (chain id 61999)
- **Contract**: `0xFB2B286Bc117d68133257631310Dc972A08935a3`

## Run locally

```bash
cd frontend
npm install
npm run dev
npm run build    # outputs frontend/dist
```

## Deploy the contract

Requires the [GenLayer CLI](https://docs.genlayer.com/) (`npx genlayer`). Set the address in `frontend/src/chain.ts` afterwards.

```bash
npx genlayer deploy --contract backend/lending-rate.py
```

## Contract methods (`LendingRate`)

| Method | Type | Description |
|--------|------|-------------|
| `monitor_rate` | write, payable | Register a market and post the integrity bond |
| `flag_anomaly` | write | Flag a monitored market for review |
| `adjudicate` | write | Compare against the peer basket; set the verdict tier |
| `update_reputation` | write | Slash or refund the bond and update demerits |
| `get_case` | view | Read a case by id |
| `get_reputation` | view | Accumulated demerits for an operator |
| `get_pool_balance` | view | Slash pool balance |
| `get_counts` | view | `next_id \|\| ruled \|\| manipulated \|\| slash_pool` |

## License

MIT
