The **Activity Alignment** process in *SimPaths* is used to calibrate the **labor supply model** so that simulated employment rates match their **target (empirical) rates** for each subgroup of benefit units.

The alignment dynamically adjusts certain **utility coefficients** in the labor supply model — specifically those linked to the **fixed costs of work participation** — until the simulated share of employed individuals aligns with the target employment share defined in `Parameters`.

This calibration ensures that simulated labor market outcomes reflect observed employment behavior in each demographic subgroup.

---

## 1. Main Class: `ActivityAlignmentV2`
- **Implements:** `IEvaluation`  
- **Primary Role:** Defines the function `f(x) = target - simulated(x)`, where `x` is a utility adjustment coefficient. In the current version of **SimPathsEU**, this corresponds to a fixed cost associated with entering employment.


For each subgroup (e.g., single males, couples, females with dependents), the model:

1. Defines a **target employment share** from **input data**.  
2. Computes the **simulated employment share** for given utility (adjusted fixed cost) parameters. 
3. Computes the difference between target and simulated values.

Later, `ActivityAlignmentV2` (`A.A.V2`) is used in the **root-finding process** (`RootSearch`), where a fixed-cost term is iteratively adjusted to minimize the difference between the target and simulated employment shares until convergence (i.e., until `|f(x)| < tol`).

---

## 2. Alignment Mechanism


The **utility of employment** is represented by a set of regression coefficients in the labor supply utility function.  
Among these coefficients are **fixed-cost terms** — representing the (dis)utility or setup cost associated with entering employment — these coefficients the alignmnet process adjusts.

These fixed costs differ by gender, e.g.:
- `AlignmentFixedCostMen`
- `AlignmentFixedCostWomen`

The alignment process modifies these coefficients to shift individuals’ propensity to work up or down — thereby changing the aggregate employment rate.

> **For example:** if the simulated employment rate of single females is below the empirical target,  
> the model reduces the fixed cost term (`AlignmentFixedCostWomen`) to make working relatively more attractive.

---

### 2.2 Where the Adjustment Happens

In the `ActivityAlignmentV2` class, the adjustment is handled primarily in two methods:

```java
@Override
public double evaluate(double[] args) {
    double adjustment = args[0];
    adjustCoefficients(adjustment);
    return targetAggregateShareOfEmployed - computeSimulatedShare();
}