<div align="center">
  <h1>🏡 Malaysian Property Price Classification</h1>

  <p>
    <b>A data mining project that cleans and prepares 4,000 Malaysian property listings in WEKA and classifies the property type with a J48 (C4.5) decision tree.</b>
  </p>

  <p>
    <img src="https://img.shields.io/badge/WEKA-000000?style=for-the-badge" alt="WEKA" />
    <img src="https://img.shields.io/badge/Decision%20Tree%20(J48)-2E7D32?style=for-the-badge" alt="J48" />
    <img src="https://img.shields.io/badge/Data%20Mining-1565C0?style=for-the-badge" alt="Data Mining" />
    <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" />
  </p>

  <img src="screenshots/accuracy-comparison.png" width="650" alt="J48 accuracy before (processed) and after (reduced) attribute reduction" />
</div>

---

## 📖 About The Project

Estimating a property's value in Malaysia is hard because so many factors affect it: location, size, nearby amenities, developer and tenure. This project, a university group project (ISP565 Data Mining, Universiti Teknologi MARA, 2025), builds an interpretable **decision tree** that classifies a listing's **property type** from its structural and locational features, and identifies which attributes matter most.

**Dataset:** [Raw Malaysian Housing Prices Data](https://www.kaggle.com/datasets/mcpenguin/raw-malaysian-housing-prices-data) (Kaggle), 4,001 listings with 32 attributes, such as bedrooms, bathrooms, property size, developer, tenure, completion year, floors, total units, facilities, nearby amenities and price.

**Target class:** Property Type (Condominium, Apartment, Service Residence, Flat, Studio, Duplex, Townhouse Condo, Others).

---

## 🔄 Methodology (CRISP-DM)

```mermaid
flowchart LR
    A[Business<br/>Understanding] --> B[Data<br/>Understanding]
    B --> C[Data Preparation<br/>clean · transform · reduce]
    C --> D[Modelling<br/>J48 Decision Tree]
    D --> E[Evaluation<br/>CV & % split]
```

### 1. Data Cleaning
- **Missing values:** filled with WEKA's `ReplaceMissingValues` (mode for nominal, mean for numeric). The worst attributes were Completion Year (51% missing), Total Units (48%), # of Floors (44%) and Developer (43%).
- **Outliers:** flagged with the `InterquartileRange` filter.

### 2. Transformation
- **Normalisation:** min-max scaling to [0, 1] for Bedroom, Bathroom, Property Size, Ad List, Completion Year, # of Floors, Total Units and Price.
- **Discretisation:** Property Size (Small / Medium / Large), # of Floors (Low / Medium / High), Total Units (Few / Moderate / Many) and Price (Low / Medium / High).
- **Attribute construction** with `AddExpression`:
  - `TotalRooms = Bedroom + Bathroom`
  - `PropertyAge = 2025 - Completion Year`
- **`RemoveUseless`:** confirmed that no attribute was constant.

### 3. Reduction
Attributes ranked with **Information Gain** (`InfoGainAttributeEval` + `Ranker`). The top three were Address, Facilities and Developer. The 7 least informative attributes were removed, leaving 10.

---

## 📈 Results (J48 Decision Tree)

| Validation | Processed dataset (19 attributes) | Reduced dataset (10 attributes) |
| :--- | :---: | :---: |
| 10-fold cross-validation | 74.93% | **69.08%** |
| 20-fold cross-validation | **76.73%** | 66.00% |
| 70 : 30 percentage split | 73.00% | 64.58% |
| 80 : 20 percentage split | 74.63% | 65.25% |


**Findings**
- The **processed dataset** reached the best accuracy, **76.73%** with 20-fold cross-validation. On the reduced dataset, 10-fold cross-validation scored best (69.08%).
- Removing attributes made the model smaller and faster, but cost accuracy at every setting. The attributes taken out still carried useful information.
- **Developer**, **Address** and **Facilities** carry the most information, so a property's type depends heavily on who built it and where it is.
- Condominium, Apartment and Service Residence (most of the data) are classified best. Rare classes such as Duplex and Townhouse Condo have too few examples to learn.

---

## 🖼️ Gallery

- **Information Gain attribute ranking (WEKA):** <br> <img src="screenshots/information-gain-ranking.png" width="650" />
- **J48 result, 10-fold cross-validation (reduced dataset):** <br> <img src="screenshots/j48-10-fold-cv.png" width="700" />
- **Dataset after preparation and reduction:** <br> <img src="screenshots/reduced-dataset.png" width="700" />

---

## 🧰 Tools

| Category | Tools |
| :--- | :--- |
| **Data Mining** | WEKA 3.8 (Preprocess, Select Attributes, Classify) |
| **Algorithm** | J48 (C4.5 decision tree) |
| **Evaluation** | k-fold cross-validation, percentage split, confusion matrix, precision / recall |
| **Data Source** | Kaggle |

---

## 👤 Author

**Muhamad Haziq Iqmal bin Mohd Izani** (group project, CDCS2305C2)<br>
Universiti Teknologi MARA (UiTM)
