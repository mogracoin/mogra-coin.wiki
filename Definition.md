## MOGRA Smart assets are unique virtual currency tokens that may represent a tangible real-world asset, or a non-tangible ownership that can be purchased, sold, or exchanged as defined by the rules of a script on the Waves blockchain network.

In simple words, Smart assets are assets with an attached script which validates every transaction within that asset.

assetId	Token ID: base58 encoded byte array. The token ID is calculated as a hash of the token parameters upon issue. See also the Token ID article
issueHeight	Blockchain height (the sequence number of the block) at which the token is issued
issueTimestamp	Token issue timestamp: Unix time in milliseconds
issuer	Address of issuer account: base58 encoded byte array
issuerPublicKey	Public key of issuer account: base58 encoded byte array
name	Token name. From 4 to 16 bytes (1 character can take up to 4 bytes)
description	Token description. From 0 to 1000 bytes
decimals	Number of decimal places, from 0 to 8
reissuable	Reissue availability flag
quantity	Total supply of token on the blockchain specified in atomic units. From 1 to 9,223,372,036,854,775,807. Total supply can change as a result of reissue or burning, see Token Operations below
scripted	There being a script: true for smart asset, false for regular token. More about smart assets
minSponsoredAssetFee	For sponsored asset only: an amount of asset that is equivalent to 0.001 WAVES More about sponsorship
originTransactionId	ID of the transaction that issued the token: base58 encoded byte array
scriptDetails	For smart asset only: asset script and its attributes