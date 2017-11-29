`ico/Token.sol`: ERC-20 Token contract for platform, is [`utils/Owned`](utils), implements [`utils/ERC20Token`](utils) interface
* Standard token including allowance workflow
* Options including decimal point, ticker symbol, description (see `project.json` for settings)
* Fragmented into `TokenNoDecimals` and `Token` so that testing can using `TokenNoDecimals` to show that decimal math works properly for the decimals chosen