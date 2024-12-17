### 1. **Token Decimals stored immutably in oracle as gas savings.**

Could be an issue for non-standard ERC20s whose decimals can change. more context [here](https://github.com/lumoswiz/cow-amm-lp-oracle/pull/7).

### 2. **oracle.latesRoundData() choice of updatedAt**

`updatedAt` return value uses the update timestamp of the oldest price feed. More Context [here](https://github.com/lumoswiz/cow-amm-lp-oracle/issues/11#issuecomment-2548027571)

### 3. **Underlying Pool Assets must have <=18 decimals**

The Oracle Deployment currently reverts on tokens with > 18 decimals. This could potentially be adjusted upon request.


