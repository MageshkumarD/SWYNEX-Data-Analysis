
# 🛒 TN Superstore Data Cleaning

### Turning a messy sales dataset into analysis-ready data

---

## 📌 About the Project

This project cleans a messy **Tamil Nadu Superstore** sales dataset using **Python** and **Pandas** in a Jupyter Notebook (`Data_Cleaning.ipynb`). The goal: fix inconsistent text, wrong data types, duplicates and missing values so the data is ready for analysis.

---

## 📊 At a Glance

| Metric | Before | After |
|:--|:--:|:--:|
| 🧾 Rows | 800 | **775** |
| 🧱 Columns | 14 | **14** |
| 🔁 Duplicate rows | 25 | **0** |
| ❓ Missing values | Yes (5 columns, 108 cells) | **0** |
| 🔤 Numeric columns stored as text | 5 | **0** |

---

## 🔍 Issues Identified

| # | Issue | Example |
|:-:|:--|:--|
| 1 | ❓ Missing values | Customer Name, Segment, Discount, Sales, Profit |
| 2 | 🔁 Exact duplicate records | 25 rows |
| 3 | 🔢 Numbers stored as text | Quantity, Unit Price, Discount, Sales, Profit |
| 4 | 🔤 Inconsistent text | `consumer`, `CORPORATE`, `Home-Office` |
| 5 | 📍 Alternate names and abbreviations | `E.`, `Cntrl`, `Trichy`, `Madras` |
| 6 | 🔢 Quantities as words or units | `five`, `3 units`, `7pcs` |
| 7 | 💸 Mixed discount formats | `20%` vs `0.2` |
| 8 | 🗂️ Category not matching Sub-Category | Phones filed under Office Supplies |

---

## 🛠️ Cleaning Steps

1. 📥 **Load and inspect:** checked shape, data types, missing values and duplicates
2. 🧹 **Remove duplicates:** dropped 25 identical rows (800 → 775)
3. ✂️ **Trim whitespace** in all text columns
4. 🔤 **Standardise text**
   - **Segment:** unified case, `Home-Office` → `Home Office`
   - **Region:** `E.` `W.` `S.` `Cntrl` expanded to East, West, South, Central
   - **District:** unified case, then mapped alternate names to official ones
   - **Customer Name:** converted to title case
5. 🔢 **Fix Quantity:** converted words and unit text to integers
6. 💸 **Fix Discount:** removed `%` signs and converted values above 1 to fractions
7. 🧬 **Convert data types:** floats for Unit Price, Discount, Sales and Profit; datetime for Order Date and Ship Date
8. 🩹 **Handle missing values**
   - Customer Name → `Unknown` (28 rows)
   - Segment → filled with an existing segment value (the notebook's `Not Specified` step does not appear in the saved CSV)
   - Unit Price, Discount and Profit → column median
   - Sales → recalculated as `Quantity × Unit Price × (1 − Discount)`
9. 🗂️ **Correct Category:** reassigned from Sub-Category
10. 💾 **Save** the cleaned dataset to CSV

---

## 📍 District Name Mapping

| Original | Standardised |
|:--|:--|
| Tanjore | Thanjavur |
| Trichy | Tiruchirappalli |
| Madras | Chennai |
| Kovai | Coimbatore |
| Tuticorin | Thoothukudi |
| Nellai | Tirunelveli |

---

## 🗂️ Category Mapping

| Category | Sub-Categories |
|:--|:--|
| 💻 Technology | Accessories, Phones, Copiers |
| 📎 Office Supplies | Binders, Paper, Pens |
| 🪑 Furniture | Bookcases, Chairs, Tables |

---

## ✅ Final Results

- 🧾 **775** rows × **14** columns
- ❓ **0** missing values
- 🔁 **0** duplicate records

---

## ⚠️ Assumptions and Limitations

- 🧮 Median-filled Unit Price, Discount and Profit values are **estimates**, not original data. Treat those rows with caution.
- 💰 Sales was recalculated for all rows. Where Unit Price was median-filled, Sales may differ from the original value.
- 🗂️ When Category and Sub-Category disagreed, Sub-Category was assumed to be correct.
- 🔁 Only exact duplicate rows were removed. Repeated Order IDs with different data were not checked.
- 🚚 Ship Date was converted to a date type but **not yet validated** against Order Date. Invalid ship dates and shipping duration are a planned next step.

---

## 💻 Tools Used

`Python` · `Pandas` · `NumPy` · `Jupyter Notebook`

---

### 🎯 Conclusion

The dataset is now consistent, correctly typed and complete, with every assumption documented above.
