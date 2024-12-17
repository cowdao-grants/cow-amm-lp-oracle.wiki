[Implementation Decisions](https://github.com/lumoswiz/cow-amm-lp-oracle/wiki/Implementation-Decisions-Log)

## Potential Issues

### Large Initial Pool Imbalances

Tests on the LP oracle concept, namely `_simulatePoolReserves`, show that if the pool is "very" imbalanced, the adjusted reserves are also imbalanced. 

### **Example:**
When the pool state is initially 10% imbalanced, the adjusted state becomes approximately 0.84% imbalanced. 
Beyond 10%, this imbalance appears to grow quadratically or perhaps cubically, although the curve has not yet been fitted. 

It may be worth considering the inclusion of a revert “guard” on the oracle if the adjusted state exceeds, say, 1% imbalance.

### **Questions & Thoughts:**
It is unusual that we can directly determine the pool imbalance within the contract. This seems to imply we could determine the correct value.

The order adjustment should "converge" to a balanced pool state, so we could recursively apply orders to reach the desired state.


### **Visualization:**

Here is the data table for a Mock 50:50 ETH<>USD Pool with ETH/USD price at 3000:1 (however I believe the results to be independent of the prices/tokens). Left column showing initial pool imbalance (%) and right column showing adjusted pool imbalance (%) after cow order has been applied.

<img src="https://github.com/user-attachments/assets/8ad6424a-c393-4cd7-9cbe-20ebd6dd3df3" alt="DataPointsPlot" width="50%">

| Initial | Adjusted |
|---------|---------|
| 0.99    | 0.00    |
| 1.96    | 0.00    |
| 2.91    | 0.02    |
| 3.84    | 0.03    |
| 4.76    | 0.05    |
| 9.09    | 0.22    |
| 13.04   | 0.48    |
| 16.66   | 0.82    |
| 20.00   | 1.23    |
| 23.07   | 1.70    |
| 33.33   | 3.99    |
| 42.85   | 7.43    |
| 50.00   | 11.11   |
| 55.55   | 14.79   |
| 60.00   | 18.36   |
| 66.66   | 24.99   |
| 71.42   | 30.86   |
| 75.00   | 35.99   |
| 77.77   | 40.49   |
| 80.00   | 44.44   |
| 86.66   | 58.47   |
| 90.00   | 66.94   |
| 92.00   | 72.56   |
| 93.33   | 76.56   |
| 95.00   | 81.85   |
| 98.00   | 92.31   |
| 99.00   | 96.07   |









