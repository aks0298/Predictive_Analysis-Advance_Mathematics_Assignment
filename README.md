# 📊 Probability Density Function using Non-Linear Model

This project estimates the parameters of a probability density function using a non-linear transformation of real-world data and Maximum Likelihood Estimation (MLE).

---

# 1️⃣ Methodology

The complete workflow of this project is:

**Data Collection → Column Selection → Data Transformation → Parameter & Probability Function Estimation → Parameter Output**

Detailed steps:

- Load dataset from a CSV file  
- Extract the required feature column (`no2`)  
- Remove missing values and convert to numeric format  
- Apply a non-linear transformation to the data  
- Define a probability density model  
- Construct a negative log-likelihood function  
- Estimate parameters using numerical optimization  
- Print the optimal parameter values  

---

# 2️⃣ Description

**Dataset:** `data.csv`  
**Target Column:** `no2`

The selected column values are transformed using a non-linear function:


where:

- `x` = original values from `no2` column  
- `a` and `b` = constants computed from the roll number  
- The transformation introduces controlled non-linearity into the dataset  

After transformation, the probability density function is modeled as:


Where:

- **λ (lambda)** → controls spread/shape  
- **μ (mu)** → mean/location parameter  
- **c** → scaling constant  

Parameter estimation is performed by minimizing the **negative log-likelihood** of the transformed data using the **L-BFGS-B optimization algorithm**.

---

# 3️⃣ Objectives

- ✅ Transform real dataset values using a non-linear model  
- ✅ Build a probability density function  
- ✅ Estimate unknown parameters from data  
- ✅ Apply Maximum Likelihood Estimation (MLE)  
- ✅ Use numerical optimization techniques  
- ✅ Output optimal values of parameters (`lambda`, `mu`, `c`)  

---

# 4️⃣ Tools & Libraries Used

- Python  
- NumPy  
- Pandas  
- SciPy (Optimization module)

---

# 5️⃣ Results

- The optimization process estimates the best-fit parameters  
- Final values of **lambda**, **mu**, and **c** are printed  
- The fitted function represents the estimated probability density of the transformed variable  

### Sample Output

## Output

![Output Screenshot](output.png)
