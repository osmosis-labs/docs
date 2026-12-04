---
description: Ecosystem projects and libraries built around Osmosis.
---

# External Projects

Osmosis integrates with a range of external projects and is supported by a wider ecosystem of open-source tooling. This page collects the integration guides maintained here alongside the external libraries most useful when building on Osmosis.

## Integration guides

- SubQuery: [How to Integrate with SubQuery](./subquery.md)

## Osmosis packages

Osmosis Labs maintains several TypeScript packages in the [osmosis-frontend monorepo](https://github.com/osmosis-labs/osmosis-frontend/tree/master/packages), including:

- [`@osmosis-labs/math`](https://github.com/osmosis-labs/osmosis-frontend/tree/master/packages/math): math functions for the Osmosis AMM, useful for estimating state changes.

These are developed in the monorepo; the standalone npm publishes can lag, so check the repo for the current source.

## Ecosystem tooling

Cosmos-wide libraries commonly used when building Osmosis frontends and integrations:

- [create-cosmos-app](https://github.com/hyperweb-io/create-cosmos-app): scaffold a Cosmos dapp with wallet, signing, and proto support preconfigured.
- [chain-registry](https://github.com/cosmos/chain-registry): the canonical source of chain metadata, assets, and IBC connections.
- [ts-codegen](https://github.com/hyperweb-io/ts-codegen): generate TypeScript clients and message composers from CosmWasm contract schemas.

## Data APIs

Hosted APIs that return Osmosis wallet and market data without running your own node or indexer:

- [CoinStats API](https://coinstats.app/api?utm_source=osmosis&utm_medium=ecosystem_listing): REST API for Osmosis wallet balances, including staked OSMO and pending staking rewards (connection ID `osmosis-wallet`), plus crypto prices and market data from 200+ exchanges. See the [docs](https://coinstats.app/api-docs/wallet/other-chains); the free plan includes 20,000 credits per month.

If you represent a project interested in being listed, we welcome your contribution. Kindly submit a Pull Request at [github.com/osmosis-labs/docs](https://github.com/osmosis-labs/docs).
