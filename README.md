# SDF Tracked Assets

A daily list of Stellar assets that the Stellar Development Foundation (SDF) tracks for network analytics. It covers assets on the Stellar public network (mainnet). The list follows [SEP-42](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0042.md), the Stellar standard for asset lists, so wallets, explorers and other apps can load it to show an asset's name, issuer and logo.

The list is served from:

```
https://assets.stellar.org/assetlist.json
```

This repo holds the documentation and the form for reporting problems. The list file itself is not stored here.

## What each entry holds

| Field      | What it is                                                                                                                                                        |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `code`     | The asset code. For a token that exists only as a smart contract, usually the value its `symbol()` function returns.                                              |
| `issuer`   | The Stellar account that issued the asset. Left out for contract-only tokens.                                                                                     |
| `contract` | The asset's smart contract address. For a classic asset, its Stellar Asset Contract address, which can be listed before that contract is deployed on the network. |
| `name`     | Display name for the asset.                                                                                                                                       |
| `org`      | The company that issues the asset.                                                                                                                                |
| `domain`   | The home domain set on the issuer's account. Left out when none is set, and for contract-only tokens.                                                             |
| `decimals` | Number of decimal places to display. Left out when it isn't known.                                                                                                |
| `icon`     | Link to the logo the issuer publishes in its own `stellar.toml`. SDF links to it and does not host a copy. Left out when there is none.                           |

## Which assets are listed

The list covers assets the SDF data team tracks for network analytics. It is not every asset on Stellar, and meeting the condition below does not add an asset to the list.

Before any asset is listed, its issuer must have publicly tied itself to that exact asset through its own channels: the home domain on its issuer account, its `stellar.toml`, or its own website.

SDF's data team maintains the list. We don't take requests to add assets, and SDF takes no payment for including one.

## Updates

The list is rebuilt every day. Its `version` changes when the assets change: the first number when an asset is added or removed, an asset's contract changes, or entries gain a new field; the second when other asset details change. A change to the list's description alone keeps the same version. Apps that use the list should fetch it daily.

## Report a problem

To report wrong details or an asset that shouldn't be on the list, [open a report](https://github.com/stellar/stellar-asset-list/issues/new/choose). If you're the issuer of a listed asset and want it removed, use the same form.

## Disclaimer

This list is for information only. It is not investment advice, and an asset's inclusion is not an endorsement or a recommendation of the asset or its issuer.

This list is compiled from public data and may contain errors or omissions. It is provided as is, without warranty. Report issues at https://github.com/stellar/stellar-asset-list/issues.

Assets on this list may be subject to issuer eligibility, KYC, or transfer restrictions that this list does not show. Check with the issuer before acquiring any asset.

## License

The list is released under [CC0 1.0 Universal](LICENSE).

Asset names, issuer names, and linked logos belong to their respective owners and are not licensed under CC0 1.0 Universal.
