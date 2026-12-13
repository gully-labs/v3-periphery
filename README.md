<!-- gully-header:start (generated: gully-labs/.github brand/readme, do not edit by hand) -->
<a href="https://gullychain.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-periphery-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-periphery-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-periphery-dark.svg">
    <img alt="Gully Chain: v3-periphery. Positions and router for Gully Swap. Uniswap v3 periphery: positions and router for Gully Swap." src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-periphery-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-dark.svg"><img alt="Website: gullychain.xyz" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-light.svg" height="40"></picture></a>
  <a href="https://docs.gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-dark.svg"><img alt="Docs" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-light.svg" height="40"></picture></a>
  <a href="https://testnet.gullyscan.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-dark.svg"><img alt="Gully Chain Testnet explorer" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-light.svg" height="40"></picture></a>
  <a href="https://x.com/Gully_Chain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-dark.svg"><img alt="Gully Chain on X" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-light.svg" height="40"></picture></a>
  <a href="https://t.me/GullyChain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-dark.svg"><img alt="Gully Chain news on Telegram" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-light.svg" height="40"></picture></a>
  <a href="https://discord.com/invite/tY2ErsNNBp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-dark.svg"><img alt="Gully Chain on Discord" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-light.svg" height="40"></picture></a>
  <a href="https://github.com/gully-labs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-dark.svg"><img alt="Gully Labs on GitHub" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-light.svg" height="40"></picture></a>
</p>

<p align="center"><sub>A Gully Chain fork of <a href="https://github.com/Uniswap/v3-periphery">Uniswap/v3-periphery</a>, maintained by <a href="https://gullylabs.xyz">Gully Labs</a>. Used under its GPL-2.0 licence; the upstream LICENSE, copyright and attribution notices are kept unchanged. The upstream README follows below as published. Not affiliated with or endorsed by Uniswap.</sub></p>

---
<!-- gully-header:end -->

# Uniswap V3 Periphery

[![Tests](https://github.com/Uniswap/uniswap-v3-periphery/workflows/Tests/badge.svg)](https://github.com/Uniswap/uniswap-v3-periphery/actions?query=workflow%3ATests)
[![Lint](https://github.com/Uniswap/uniswap-v3-periphery/workflows/Lint/badge.svg)](https://github.com/Uniswap/uniswap-v3-periphery/actions?query=workflow%3ALint)

This repository contains the periphery smart contracts for the Uniswap V3 Protocol.
For the lower level core contracts, see the [uniswap-v3-core](https://github.com/Uniswap/uniswap-v3-core)
repository.

## Bug bounty

This repository is subject to the Uniswap V3 bug bounty program,
per the terms defined [here](./bug-bounty.md).

## Local deployment

In order to deploy this code to a local testnet, you should install the npm package
`@uniswap/v3-periphery`
and import bytecode imported from artifacts located at
`@uniswap/v3-periphery/artifacts/contracts/*/*.json`.
For example:

```typescript
import {
  abi as SWAP_ROUTER_ABI,
  bytecode as SWAP_ROUTER_BYTECODE,
} from '@uniswap/v3-periphery/artifacts/contracts/SwapRouter.sol/SwapRouter.json'

// deploy the bytecode
```

This will ensure that you are testing against the same bytecode that is deployed to
mainnet and public testnets, and all Uniswap code will correctly interoperate with
your local deployment.

## Using solidity interfaces

The Uniswap v3 periphery interfaces are available for import into solidity smart contracts
via the npm artifact `@uniswap/v3-periphery`, e.g.:

```solidity
import '@uniswap/v3-periphery/contracts/interfaces/ISwapRouter.sol';

contract MyContract {
  ISwapRouter router;

  function doSomethingWithSwapRouter() {
    // router.exactInput(...);
  }
}

```


<!-- gully-footer:start -->
---

<p align="center">
  <a href="https://gullylabs.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/gully-labs-powered-by-dark.svg">
      <img alt="Powered by Gully Labs" src=".github/assets/gully-labs-powered-by-light.svg" width="256" height="88">
    </picture>
  </a>
</p>
<!-- gully-footer:end -->
