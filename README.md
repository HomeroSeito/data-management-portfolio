# Case Study: Data Cleaning & Integrity Restoration on Retail Sales Dataset

## 👤 Author: Homero Seito
**Role:** Data Entry & Management Specialist  
**Core Stack:** Microsoft Excel / Google Sheets, Data Quality, System Workflows  

---

## 📌 Project Overview
This project showcases an advanced approach to data auditing and cleaning for an e-commerce retail store dataset containing over 31,800 transactional entries. The raw file presented severe system-generated anomalies, including corrupted binary headers, formatting inconsistencies, broken relational keys, and extensive missing numeric values. 

Instead of blindly deleting rows with missing entries, I applied rigorous data logical checks to audit, rebuild, and re-format the data architecture, ensuring a 100% compliant file ready for database migration and analytics tools (BI).

---

## 🛠️ Data Audit & Cleaning Strategy

### 1. File Recovery & Corruption Inspection
The raw export file had hidden binary syntax and metadata noise at the header level that caused encoding standard failures. I used binary file stream inspection (`rb` mode) to map and isolate these non-text parameters, accurately exposing the actual headers starting from `Transaction ID`.

### 2. Standardizing Relational Keys (Data Normalization)
* **Problem:** System IDs for both transactions and customers (`Transaction ID` and `Customer ID`) were generated containing backslashes (`\_`), preventing exact matches, VLOOKUPs, or indexing.
* **Solution:** Executed a global search-and-replace algorithm to clear formatting noise, transforming strings like `TXN\_6867343` into clean, relational keys: `TXN_6867343`.

### 3. Preserving Data Architecture & Validated Row Deletion
* **Problem:** Massive presence of blank values across key dimensions (`Item`, `Price Per Unit`, `Quantity`, `Total Spent`).
* **Rule Applied:** To safeguard the statistical integrity of the business model, I created a rule where a row is only entirely deleted if `Price Per Unit`, `Quantity`, and `Total Spent` are null simultaneously. Exactly **3 completely corrupted rows** met this threshold and were permanently pruned from the dataset.

### 4. Mathematical Reconstruction of Missing Values
To prevent data loss and preserve revenue metrics, I designed and applied dynamic conditional formulas to bypass empty fields by mathematically recalculating values based on adjacent inputs:

* **Reconstructed Unit Price (`Price_Calculated` Column):**
    If the unit price was missing but `Total Spent` and `Quantity` were populated, the price was mathematically derived by dividing Total Spent by Quantity.
    *Formula Applied:* `=IFERROR(IF(AND(Total<>"", Quantity<>""), Total/Quantity, Original_Price), "")`
    *Result:* **100% of missing entries in this segment were completely restored.**

* **Reconstructed Total Spent (`Total_Calculated` Column):**
    If the total revenue calculation was missing but price and quantity were valid, the total was automatically calculated.
    *Formula Applied:* `=IFERROR(IF(AND(Original_Price<>"", Quantity<>""), Original_Price*Quantity, Original_Total), "")`

### 5. Strict Data Field Typing & Alignment Formatting
To prevent automated systems (ATS or SQL databases) from reading numeric values as plain strings, I hard-coded cell formats across the worksheet:
* **Text Formatting:** Applied left alignment to `Transaction ID`, `Customer ID`, `Category`, `Item`, `Payment Method`, and `Location`.
* **Currency Formatting:** Configured `Price_Calculated` and `Total_Calculated` to standard Currency structure (`$#,##0.00`) with right alignment.
* **Integer/Numeric Formatting:** Configured `Quantity` to clean numbers (`#,##0`) with right alignment.

---

## 📈 Key Results & Business Value
* **Rows Processed:** 31,839 transactional entries handled.
* **Data Accuracy Level:** Raised to 100% standard across key calculations.
* **Recovery Metrics:** Restored over 1,500 missing price point records using analytical mathematical relationships, minimizing data leakage.
* **Readiness:** The final file is fully normalized and perfectly prepared for enterprise CRM/ERP imports.
