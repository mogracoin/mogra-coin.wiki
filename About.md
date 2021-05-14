## The volatility of popular digital assets, such as Bitcoin (BTC), Ether (ETH), or WAVES, make them difficult to be used as a common currency or a financial instrument for low-risk savings. The mass adoption of cryptocurrency is hindered by these characteristics, which therefore prevent the developers of decentralized applications, product builders, financial institutions, traders, and retail merchants from integrating this technology into their workflow.
In order to tackle the volatility problem, several fiat-based stablecoins like USDT, TUSD, GUSD, or USDC were created. The main issue with these cryptocurrencies is that they are backed by centralized entities that have to be relied upon in keeping sufficient fund reserves to back the stablecoin tokens released on the market, which is not always the case. In this paper, the above-mentioned difficulties are analyzed and possible solutions that underlie the concept of Mogra, an algorithmic stablecoin protocol, are described.
Mogra Protocol eschews the potentially untrustworthy fiat reserve strategy in favor of an algorithmic approach that uses a native token of a public blockchain platform (such as ETH, WAVES or ATOM) as a reserve currency locked on the smart contract. There can be different variations of Mogra-based stablecoins, depending on which external asset it is pegged to: USD-Mogra (USDM), EUR-Mogra, BTC-Mogra, S&P 500-Mogra, and so on. The exchange rate of the stablecoin to the reserve token is determined by a set of external oracles. In some cases, the full redemption of the stablecoin may become impossible due to volatility of the crypto market, or the diminishing value of the underlying asset during a bearish trend. To counter this, a new token instrument can be added, which ensures that in case of diminishing reserves in underlying assets, there is an incentive to replenish those reserves through the purchase of a so-called Mogra system base token (MUSD). The swapping of Mogra tokens is administered via the smart contract. In addition, other liquidity applications of Mogra base tokens can be implemented.
Mogra Protocol can provide a deflationary mechanism for DeFi-oriented blockchain platforms such as Ethereum, EOS, Cosmos, or Waves. This document describes a protocol implementation on the Waves Platform blockchain, which is a well-known example of a DeFi platform with staking functionality.

Token (Asset)
Token is a digital asset on the blockchain. A token can be used:

as a cryptocurrency to pay for goods and services within a project, as well as for crowdfunding;
as an object or resource in games etc.
A token can represent a physical or an intangible object.

The words “token” and “asset” are used interchangeably in the Waves ecosystem.

WAVES is the native token on the Waves blockchain; more about it in the WAVES article.

All other tokens are custom tokens issued on behalf of some account. Any account that has enough WAVES to pay a fee can issue its own token. The new token is immediately available:

for transfers between accounts,
for trading on Waves.Exchange (opens new window)developed by the third-party team from the community (except for NFTs; smart assets trading is temporarily unavailable),
for payments attached to dApp script invocation.