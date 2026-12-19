# 🍽️ Zomato Restaurant Exploratory Data Analysis (EDA)

An end-to-end exploratory data analysis of **148 restaurant listings** from Zomato, built with Python (Pandas, Matplotlib, Seaborn). The project cleans the raw data and answers 10 business questions about votes, ratings, pricing, table booking and online ordering.

---

## 📌 Table of Contents
- [Business Problem](#-business-problem)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Data Cleaning](#-data-cleaning)
- [Analysis & Key Findings](#-analysis--key-findings)
- [Recommendations](#-recommendations)
- [Limitations](#-limitations)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)

---

## 🎯 Business Problem
Understand what drives restaurant popularity and performance on Zomato by answering:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. What type of restaurant do the majority of customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode – online or offline – gets better ratings?
10. Which restaurant types have more offline-ordering records?

## 📂 Dataset
File: `zomato_data.csv` (148 rows × 7 columns, no missing values, no duplicates).

> ⚠️ Place `zomato_data.csv` in the project root before running the notebook (it is not bundled in this repo).

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Whether online ordering is available (Yes/No) |
| `Book_Table` | Whether table booking is available (Yes/No) |
| `Rate` | Rating in `x.x/5` format (converted to float) |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two (renamed to `approx_cost`) |
| `Listed_In(Type)` | Category: Buffet, Cafes, Dining, other |

## 🛠 Tech Stack
Python 3 · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## 🧹 Data Cleaning
- Converted `Rate` from text (`"4.1/5"`) to numeric (`4.1`) with a custom function.
- Lower-cased all column names and renamed `approx_cost(for two people)` → `approx_cost`.
- Verified **0 missing values** and **0 duplicate rows**.

## 📊 Analysis & Key Findings

### 1. Votes by restaurant type
| Type | Total votes |
|---|---|
| Dining | 20,363 |
| other | 9,367 |
| Cafes | 6,434 |
| Buffet | 3,028 |

Dining attracts ~52% of all 39,192 votes.


### 2. Table booking availability
Only **8 of 148** restaurants (5.4%) offer table booking; 140 (94.6%) do not.
<p align="center">
  <img src="https://github.com/user-attachments/assets/3824fda2-b03c-4792-a865-69a98323c675" alt="Average cost share by restaurant type" width="500">
</p>

### 3. Top 5 restaurants by votes
| Rank | Restaurant | Votes |
|---|---|---|
| 1 | Empire Restaurant | 4,884 |
| 2 | Meghana Foods | 4,401 |
| 3 | Onesta | 2,556 |
| 3 | Onesta (second listing) | 2,556 |
| 5 | Kabab Magic | 1,720 |

<p align="center">
  <img src="https://github.com/user-attachments/assets/0fce61ea-4a8f-4287-88ee-b11f878ddc92" alt="Top 5 restaurants by votes" width="500">
</p>

### 4. Rating vs votes
There is a **weak, non-linear positive relationship**. Restaurants rated below ~3.5 almost never exceed 500 votes, and the very highest vote counts occur at ratings of 4.4–4.6, but many highly rated restaurants still have few votes.
<p align="center">
  <img src="https://github.com/user-attachments/assets/464dcd3d-fee4-49c6-a26c-a6eea49dd565" alt="Rating vs votes" width="500">
</p>

### 5. Average rating by type
| Type | Avg rating |
|---|---|
| other | 3.91 |
| Buffet | 3.84 |
| Cafes | 3.77 |
| Dining | 3.57 |
<p align="center">
  <img src="https://github.com/user-attachments/assets/177c1586-2eae-44cb-b32a-407a05254d38" alt="Number of restaurants by type" width="500">
</p>

### 6. Where most restaurants/customers are
**Dining** dominates with 110 of 148 records (74%), followed by Cafes (23), other (8) and Buffet (7).
<p align="center">
  <img src="https://github.com/user-attachments/assets/46cd6e96-4d0b-4503-9c61-1c8666cfd1e3" alt="Number of restaurants by type" width="500">
</p>

### 7. Most common ratings
Ratings are roughly bell-shaped (range 2.6–4.6). The most common band is **3.8–4.0** (30 restaurants), followed by 3.6–3.8 (26).

<p align="center">
  <img src="https://github.com/user-attachments/assets/24f7ac06-914a-423d-ae1a-6b27ecfeb020" alt="Rating distribution" width="500">
</p>

### 8. Average cost for two
| Type | Avg cost (₹) |
|---|---|
| Buffet | 671.43 |
| other | 668.75 |
| Cafes | 545.65 |
| Dining | 357.27 |

**Buffet** is the most expensive. The pie below shows each type's share of the combined average cost.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e0a20b9e-3831-4b79-88e9-e393bf373abb" alt="Ratings by online order availability" width="500">
</p>

### 9. Online vs offline ratings
Restaurants that accept online orders are rated higher: median ≈ **3.9** vs ≈ **3.4** for offline-only.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e0a20b9e-3831-4b79-88e9-e393bf373abb" alt="Ratings by online order availability" width="500">
</p>

### 10. Offline-ordering records by type
| Type | Offline (No) | Online (Yes) |
|---|---|---|
| Buffet | 3 | 4 |
| Cafes | 8 | 15 |
| **Dining** | **77** | 33 |
| other | 2 | 6 |

**Dining** has by far the most offline-only records (77 of 90 in total).


## 💡 Recommendations
- **Dining restaurants should add online ordering** – 70% of them are offline-only, and online-enabled restaurants are rated noticeably higher.
- **Enable table booking** – only 5.4% offer it, so it is an easy differentiator.
- **Focus on votes, not only ratings** – high ratings alone do not guarantee visibility; encourage reviews.
- **Position Buffet/premium formats carefully** – they carry the highest cost for two.

## ⚠️ Limitations
- Small sample (148 restaurants) from a single snapshot; no city/locality or time information.
- Online ordering correlates with higher ratings but does **not** prove it causes them.
- Question 6 uses restaurant counts as a proxy for customer ordering behaviour (no order-level data).
- "Onesta" appears twice with identical votes; kept as two listings since the data has no duplicate rows.

## 📁 Project Structure
```
zomato-eda/
├── ZOMATO_EDA_Project.ipynb   # Full analysis notebook
├── zomato_data.csv            # Dataset (add locally)
├── images/                    # Charts used in this README
├── Zomato_EDA_Project_Report.docx
├── requirements.txt
├── .gitignore
└── README.md
```

## ▶️ How to Run
```bash
git clone https://github.com/<your-username>/zomato-eda.git
cd zomato-eda
pip install -r requirements.txt
jupyter notebook ZOMATO_EDA_Project.ipynb
```

## 👤 Author
**Laxmi Gahininath Gujar** )
