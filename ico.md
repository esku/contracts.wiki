`ico/Token.sol`: ERC-20 Token contract for platform, is `utils/Owned`, implements `utils/ERC20Token` interface
* Standard token including allowance workflow
* Options including decimal point, ticker symbol, description
* Fragmented into `TokenNoDecimals` and `Token` so that testing can using `TokenNoDecimals` to show that decimal math works properly for the decimals chosen