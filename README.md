# DeFi Oracle Integrations: Chainlink and Pyth

Small Solidity reference project showing how to read prices from **Chainlink Data Feeds** (push model) and **Pyth** (pull model). Each integration comes in two versions, a minimal one and one with security checks, so they can be compared side by side.

> **Educational code.** It is unaudited, has no test suite yet, and has [known limitations](#known-limitations). Do not use it in production as is.

## Contracts

| File | Contract | Oracle | Security checks |
|---|---|---|---|
| [`src/ChainlinkOracle.sol`](src/ChainlinkOracle.sol) | `ChainlinkOracle` | Chainlink | No |
| [`src/ChainlinkOracleChecks.sol`](src/ChainlinkOracleChecks.sol) | `SecureChainlinkOracle` | Chainlink | Yes |
| [`src/PythOracle.sol`](src/PythOracle.sol) | `PythOracle` | Pyth | No |
| [`src/PythOracleChecks.sol`](src/PythOracleChecks.sol) | `PythOracle` | Pyth | Yes |

Both Pyth files declare a contract named `PythOracle`, so use the full path to tell them apart, for example `src/PythOracleChecks.sol:PythOracle`.

## Push vs pull

- **Chainlink (push):** the oracle network writes prices on-chain when the price deviates enough or a heartbeat expires. Consumers just read the feed, and must check how old the answer is.
- **Pyth (pull):** signed prices are published off-chain. The caller fetches the update data, submits it with a fee, and reads the price in the same transaction.

## Security checks

### Chainlink

| Check | Why |
|---|---|
| `latestRoundData()` instead of `latestAnswer()` | `latestAnswer()` returns no timestamp, so freshness cannot be verified |
| `answer > 0` | Rejects zero and negative prices |
| `updatedAt > 0` | Rejects rounds without a valid timestamp |
| `block.timestamp - updatedAt <= staleFeedThreshold` | Rejects stale prices |
| `try/catch` with a secondary feed | Keeps working if the call to the primary feed reverts |
| Constructor validation | Rejects zero addresses and a zero threshold |

### Pyth

| Check | Why |
|---|---|
| `getUpdateFee()` + `updatePriceFeeds()` before reading | Refreshes the on-chain price; the Pyth contract verifies the signed data |
| `getPriceNoOlderThan()` instead of `getPriceUnsafe()` | Reverts if the price is older than `MAX_AGE_SECONDS` (1 hour) |
| `price > 0` | Rejects zero and negative prices |
| `expo >= -18` | Rejects unexpected exponents |
| `conf > 0` and confidence ratio | Rejects prices whose confidence interval is missing or too wide |

## Known limitations

- **The Chainlink fallback only covers reverts.** The `require` checks run inside the `try` success block, and `catch` does not handle reverts raised there. A stale or non-positive primary price therefore reverts the call instead of using the secondary feed.
- **One staleness threshold for both Chainlink feeds.** Each feed has its own heartbeat, so each should have its own threshold.
- **Feed decimals are not normalized.** The secondary feed may use different decimals; callers must use the returned `decimals` value.
- **The Pyth confidence check is very permissive.** With `MIN_CONFIDENCE_RATIO = 10000`, it only requires the price to be greater than the confidence interval. A 1% limit would need a value of `1000000`.
- **Excess ETH is locked in the Pyth contracts.** Anything sent above the update fee is not refunded, and there is no withdrawal function.
- **A one-hour maximum age is long for Pyth.** Latency-sensitive protocols should use a much shorter window, such as 60 seconds.
- **No L2 sequencer check.** On L2 networks, Chainlink consumers should also check the Sequencer Uptime Feed where one is available.

## Getting started

Requires [Foundry](https://book.getfoundry.sh/getting-started/installation).

```shell
git clone --recurse-submodules <repository-url>
cd <repository-folder>
forge build
```

If you cloned without submodules, run `git submodule update --init --recursive`.

## Usage

### Chainlink

Deploy with the proxy address of the feed. For ETH/USD:

| Network | Address |
|---|---|
| Ethereum Mainnet | `0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419` |
| Sepolia | `0x694AA1769357215DE4FAC081bf1f309aDC325306` |

`SecureChainlinkOracle` takes a primary feed, a secondary feed and a staleness threshold in seconds. Check addresses and heartbeats in the [Chainlink feed list](https://docs.chain.link/data-feeds/price-feeds/addresses).

```solidity
(int256 price, uint8 decimals) = oracle.getLatestPrice();
```

### Pyth

Deploy with the Pyth contract address of your network and a price feed ID. Get `updateData` off-chain from [Hermes](https://docs.pyth.network/price-feeds), then send it with the fee returned by `getUpdateFee(updateData)`. Send the exact fee: any excess is locked.

```solidity
uint256 fee = pyth.getUpdateFee(updateData);
(int64 price, uint64 conf, int32 expo) = oracle.getLatestPrice{ value: fee }(updateData);
```

The real price is `price * 10^expo`.

## Dependencies

| Library | Version |
|---|---|
| [chainlink-evm](https://github.com/smartcontractkit/chainlink-evm) | `contracts-v1.5.0` |
| [pyth-sdk-solidity](https://github.com/pyth-network/pyth-sdk-solidity) | `v2.2.0` |
| [forge-std](https://github.com/foundry-rs/forge-std) | `v1.18.0` |

## References

- [Chainlink Data Feeds](https://docs.chain.link/data-feeds) and [API reference](https://docs.chain.link/data-feeds/api-reference)
- [Pyth price feeds](https://docs.pyth.network/price-feeds) and [best practices](https://docs.pyth.network/price-feeds/core/best-practices)
