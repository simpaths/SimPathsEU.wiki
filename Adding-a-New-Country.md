This page outlines the required steps and code modifications when introducing a new country into the model.

---

## 1. Add country-specific input files

The following files need to be generated and then added to the country-specific input folder: 
1. Data Files (not uploaded to GitHub)
- **InitialPopulations** 
- **EUROMODoutput**

2. Estimation `.xlsx` Files
- **Regression estimates of the processes:** 
  - 
  - 
  - 
- **Alignment targets:**  
  - `policy_parameters.xlsx`  
- **Mortality and fertility projections**

---

## 2. Update Country-Specific Parameters
In the **country-specific folder**:

- `parameters.xlsx`  
  Likely parameters to modify:  
  - `MIN_WORK_HOURS_WEEKLY`  
  - `LO_INCOME`, `HI_INCOME` *(needed for `KeyFunction2.java`)*  
  - `MAX_LABOUR_HOURS_IN_WEEK`  
  - `MIN_HOURLY_WAGE_RATE`  
  - `SAVINGS_RATE`  

- `columns_number_parameters.xlsx`  

- `.gitignore`  
  Update to exclude new country-specific data:  
  - `InitialPopulations`  
  - `EUROMODoutput`  
  - `tax_donor_populations`

---

## 3. Update Code
The following classes are usually modified:

- **Labour.java** → add new labour categories  
- **LabourMarket.java** → add new region enums  
- **Country.java** → add new country specification  
- **Region.java** → add new region enums (**easy to miss!**)  
- **Parameters.java** → set correct `String rgn`  
- **SimPathsMultiRun.java** and **SimPathsStart.java** → add new country specification when loading `lastDatabaseCountryAndYear`

---

## 4. Important Notes
Make sure **all regression estimates** are available; otherwise adjust the SimPaths code accordingly.  

### Existing Major Differences Between EU Models
- **Italy**  
  - Labour category `"ZERO"` plus **4 additional categories** with **gender heterogeneity**.  
- **HU, IT, PL**  
  - 3 labour categories with **no gender heterogeneity**.  
- **Greece**  
  - Missing fertility process `F1a`, requiring adjustments in:  
    - Filtering condition in the **education module**  
    - Fertility expectations in **ExpectationsFactory.java**  
    - Probability of giving birth in **Person.java**  
    - **Education module** (adjusted accordingly)  

---

## 5. Parameters in `SimPathsModel.java`
Several important parameters are configured here:  
- **Alignment flags**  
- **maxAge**  
- **timeTrendStopsIn**  
- **timeTrendStopsInMonetaryProcesses**

---

⭐ **Summary:** When adding a new country, you’ll need to update **data files, country parameters, `.gitignore`, and multiple core classes** (`Labour.java`, `LabourMarket.java`, `Country.java`, `Region.java`, `Parameters.java`, `SimPaths*`).  