[Implementation Decisions](https://github.com/lumoswiz/cow-amm-lp-oracle/wiki/Implementation-Decisions-Log)

### Potential Issues

Tests on the LP oracle concept, namely `_simulatePoolReserves`, show that if the pool is "very" imbalanced, the adjusted reserves are also imbalanced. 


**Example:**
When the pool state is initially 10% imbalanced, the adjusted state becomes approximately 0.84% imbalanced. 
Beyond 10%, this imbalance appears to grow quadratically or perhaps cubically, although the curve has not yet been fitted. 

It may be worth considering the inclusion of a revert “guard” on the oracle if the adjusted state exceeds, say, 1% imbalance.

**Questions & Thoughts:**
It is unusual that we can directly determine the pool imbalance within the contract. This seems to imply we could determine the correct value.

The order adjustment should "converge" to a balanced pool state, so we could recursively apply orders to reach the desired state.
