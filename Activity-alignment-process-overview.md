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

### Step-by-Step

1. `evaluate()` receives an adjustment value from the root-search algorithm.  
2. `adjustCoefficients()` applies this adjustment to the targeted regressors (utility coefficients).  
3. The model recalculates employment outcomes via `updateLabourSupplyAndIncome()`.  
4. `computeSimulatedShare` computes the new simulated employment share.  
5. The difference between target and simulated shares (`target - simulated`) is calculated in `evaluate()` and returned to the root-search algorithm, which determines the next adjustment value.  
6. This iterative process continues until the difference is sufficiently small (i.e., below the specified tolerance level).


### 3. Subgroup Classification

The `ActivityAlignmentV2` class determines subgroup membership via the `matchesSubgroup()` method, based on the following criteria:

- **Occupancy:** e.g., couple, single male, single female  
- **At-risk-of-work flag:** `Person.atRiskOfWork()`  
- **Adult-child flag:** `Person.getAdultChildFlag()`  

This ensures that each benefit unit is correctly assigned to a single subgroup (e.g., *female adult child*, *male with dependent*, etc.).

---

Each subgroup calls `activityAlignment(...)` with its own configuration:

| **Method**                                | **Subgroup**             | **Coefficient Adjusted**                         | **OccupancyExtended Flag**    |
|-------------------------------------------|--------------------------|--------------------------------------------------|-------------------------------|
| `activityAlignmentSingleMales()`           | Single males             | `AlignmentFixedCostMen`                          | `Single_Male`                 |
| `activityAlignmentSingleACMales()`         | Adult-child males        | `AlignmentFixedCostMen`                          | `Male_AC`                     |
| `activityAlignmentSingleFemales()`         | Single females           | `AlignmentFixedCostWomen`                        | `Single_Female`               |
| `activityAlignmentSingleACFemales()`       | Adult-child females      | `AlignmentFixedCostWomen`                        | `Female_AC`                   |
| `activityAlignmentCouples()`               | Couples                  | `AlignmentFixedCostMen`, `AlignmentFixedCostWomen` | `Couple`                      |
| `activityAlignmentMaleWithDependents()`    | Males with dependents    | `AlignmentFixedCostMen`                          | `Male_With_Dependent`         |
| `activityAlignmentFemaleWithDependents()`  | Females with dependents  | `AlignmentFixedCostWomen`                        | `Female_With_Dependent`       |

Each call performs the following steps:

1. Retrieves the current adjustment from the time-series parameters.  
2. Constructs an `ActivityAlignmentV2` instance for the subgroup.  
3. Runs the root-search procedure until convergence.  
4. Stores the resulting adjustment back into the model parameters.
---
### 4. Process Flow Summary
          ┌──────────────────────────────┐
          │       Start Alignment        │
          │       (per subgroup)         │
          └───────────────┬──────────────┘
                          │
              ┌───────────▼────────────┐
              │ Instantiate            │
              │ ActivityAlignmentV2    │
              │ (define subgroup &     │
              │  regressorsToModify)   │
              └───────────┬────────────┘
                          │
              ┌───────────▼────────────┐
              │ Initialize RootSearch  │
              │ with initial Δ₀(utility│
              │  adjustment guess)     │
              └───────────┬────────────┘
                          │
                 ┌────────▼────────┐
                 │ evaluate(Δᵢ):   │ <---------------------------------------┐
                 │  • Apply Δᵢ to  │                                         │
                 │    coefficients │                                         │
                 │  • Recompute    │                                         │
                 │    labor supply │                                         │
                 │  • Compute f(Δᵢ)│                                         │
                 │    = target −   │                                         │
                 │      simulated  │                                         │
                 └────────┬────────┘                                         │
                          │                                                  │
              ┌───────────▼────────────┐                                     │
              │ RootSearch             │            NO            ┌──────────┘─────────┐
              │────────────────────────│ -----------------------> │ adjust Δᵢ₊₁        │
              │ checks if |f(Δᵢ)|      │    iteration continues   │ using root finding │
              │ < tolerance            │         (Δᵢ → Δᵢ₊₁)      └────────────────────┘
              │ Converged?             │ 
              └───────────┬────────────┘
                          │YES
                          │
                ┌─────────▼─────────┐
                │ Save final Δ*     │
                └─────────┬─────────┘
                          │
              ┌───────────▼───────────┐
              │ Alignment Complete    │
              │ for the given subgroup│
              └───────────────────────┘

