# Pharmaceutical Inventory Safety, Early Warning & Financial Control Dashboard (Power BI)

An interactive three-page **Power BI** analytics suite designed for hospital pharmacists, supply-chain managers, and healthcare decision-makers. The project unifies **early-warning alerts**, **cold-chain & stock safety monitoring**, and **financial waste control** across hospitals and central medical stores.

---

## Dashboard Preview

### Page 1: Overview & Early Warning (`النظرة الشاملة والإنذار المبكر`)
![Overview and Early Warning Dashboard](images/overview-early-warning.png)

### Page 2: Inventory Safety & Security (`أمن وسلامة المخزون الدوائي`)
![Inventory Safety and Security Dashboard](images/inventory-safety.png)

### Page 3: Financial Control & Strategic Planning (`الرقابة المالية والتخطيط الإستراتيجي`)
![Financial Control and Strategic Planning Dashboard](images/financial-control.png)

---

## Project Overview

This solution monitors pharmaceutical inventory health, batch quality outcomes, temperature/storage alerts, unjustified consumption, and financial waste across five key facilities: **Al-Hussein Teaching Hospital**, **Al-Rumaitha General Hospital**, **Al-Khidr General Hospital**, **Al-Samawah Teaching Hospital**, and **Al-Muthanna Maternity & Children's Hospital / Central Drug Store**.

### Navigation & Interactive Controls
* **Top Navigation Tabs:** Switch seamlessly between **Early Warning (`الإنذار المبكر`)**, **Inventory Safety (`أمن المخزون`)**, and **Financial Analysis (`التحليل المالي`)**.
* **Dynamic Slicers (Shared across pages):**
  * **Drug Name** (`اسم الدواء`) dropdown filter
  * **Batch Status** (`حالة الوجبة`): Failed (`فشل`), Under Inspection (`قيد الفحص`), Passed (`نجاح`)
  * **Date Range Slider:** `1/1/2025` – `12/31/2027`
  * **Damage Cause** (`سبب التلف`): Expiry (`انتهاء الصلاحية`), Poor Storage (`سوء التخزين`), Broken Packaging (`كسر في العبوات`)

---

## Page-by-Page Breakdown

### Page 1 — Overview & Early Warning (`النظرة الشاملة والإنذار المبكر`)
* **Executive KPIs:** Total inventory value (`4,414M IQD`), total financial waste (`24M IQD`), waste ratio (`0.54%`), active status alerts (`15`), stock-shortage items (`8`), and near-expiry drugs (`14`).
* **Visuals & Analytics:**
  * **Batch Failure Rate by Country of Origin:** Highlights high-failure origins (e.g., India `100.00%`, UAE `50.00%`, Japan `42.86%`, Switzerland `33.33%`, Germany `22.22%`).
  * **Monthly Consumption vs. Damaged Quantity:** Line comparison tracking consumption peaks (e.g., May/June `7.4K`, October `7.1K`) against damaged units.
  * **Financial Loss by Damage Cause:** Poor storage (`15.9M IQD`), expiry (`5.0M IQD`), and broken packaging (`2.9M IQD`).
  * **Inventory Expiry Status (Donut):** Valid (`43` / `71.67%`), near-expiry (`14` / `23.33%`), expired (`3` / `5%`).
  * ** Root Cause of Active Thermal Alerts:** AC failure (`7`), power outage (`4`), high temperature (`2`), open door (`1`), thermal leak (`1`).
  * **Batch Quality Inspection Outcomes:** Passed (`39`), Under Inspection (`10`), Failed (`11`).
  * **Top Wasting Facilities & Stores:** Ranked bar visual led by Al-Muthanna Drug Store (`830`).

### Page 2 — Inventory Safety & Security (`أمن وسلامة المخزون الدوائي`)
* **Executive KPIs:** Near-expiry stock quantity (`17K`), poor-storage damage count (`8`), quarantined stock under analysis (`10`), days since last device calibration (`90`), blocked/prohibited stock (`11`), and expired drugs (`3`).
* **Visuals & Analytics:**
  * **Critical Medications Approaching Stockout:** Monitors high-risk items (e.g., `Cataflam`, `Brufen 600mg`, `Gasmote 5mg`, `Xarelto 15mg`, `Ibuprofen 400mg`, `Zithromax 250mg`).
  * **Unjustified Drug Quantities by Hospital (Treemap):** Compares facilities led by Al-Hussein Teaching Hospital (`15K`), Al-Rumaitha General (`14K`), Maternity & Children's (`13K`), Al-Samawah Teaching (`9K`), and Al-Khidr General (`8K`).
  * **Quarantined Shipments by Country of Origin:** Tracks pending shipments from France (`3`), Italy (`2`), Jordan, Sweden, Belgium, Oman, and the Netherlands (`1` each).
  * **Cold-Chain Risk Distribution (Pie):** Normal/low vs. moderate vs. critical cooling risk (`49` / `81.67%` vs. `10` / `16.67%`).
  * **Stock Waste Index:** Side-by-side comparison of actual consumption vs. unjustified quantities across hospitals.
  * **Storage Efficiency Correlation:** Animated/interactive scatter visual linking thermal-alert frequency to drug damage volume (e.g., `Zithromax 250mg`).

### Page 3 — Financial Control & Strategic Planning (`الرقابة المالية والتخطيط الإستراتيجي`)
* **Executive KPIs:** Total current inventory value (`4,414M IQD`), unjustified consumption value (`326M IQD`), financial waste from damage (`24M IQD`), poor-storage loss (`16M IQD`), inventory value exposed to expiry risk (`1,150M IQD`), and highest unit cost (`Xarelto 15mg` at `55K IQD`).
* **Visuals & Analytics:**
  * **Financial Value Distribution by Hospital:** Ranked columns led by Al-Hussein Teaching (`1,265M`), Al-Rumaitha General (`962M`), Maternity & Children's (`793M`), Al-Samawah Teaching, and Al-Khidr General (`624M`).
  * **Financial Value Waterfall (`رحلة القيمة المالية`):** Traces increases, decreases, and net budget impact across items/periods.
  * **Spending Efficiency vs. Waste Index:** Combo visual tracking inventory value against financial waste and unjustified consumption per hospital.
  * **Financial Waste Breakdown by Damage Cause (Donut):** Poor storage (`16M IQD` / `66%+`), expiry (`5M+ IQD`), broken packaging (`3M IQD` / `12.22%`).
  * **Top Budget-Consuming Medications:** Highlights `Nexium 40mg` (`235M`), `Crestor 10mg` (`205M`), `Janumet 50/1000` (`185M`), `Norvasc 10mg` (`164M`), and `Plavix 75mg`.
  * **Storage Efficiency (Financial View):** Correlates thermal alerts with monetary value of damaged stock.

---

## Key Insights

* **Poor Storage Drives Most Financial Loss:** Out of `24M IQD` in total damage-related waste, **`15.9M–16M IQD` (~66%)** stems from poor storage conditions—making AC reliability (`7` alerts) and power backups (`4` alerts) the highest-ROI intervention.
* **Significant Expiry Exposure:** Although current waste sits at `0.54%` of total inventory (`4,414M IQD`), **`1,150M IQD`** is exposed to upcoming expiry risk, requiring urgent rotation of the `14` near-expiry batches (`17K` units).
* **Quality & Origin Monitoring:** With `11` failed batches and `10` under inspection out of `60` total batches, targeted supplier audits should focus on origins with elevated failure rates (e.g., India and UAE in this dataset).
* **Concentrated Budget & Unjustified Use:** High-value medications (`Nexium`, `Crestor`, `Janumet`, `Norvasc`, `Plavix`) and top hospitals (`Al-Hussein Teaching`, `Al-Rumaitha General`) account for the bulk of both inventory value and unjustified consumption (`326M IQD`).

---

## Tools & Skills

* **Power BI Desktop** (multi-page navigation, interactive slicers, treemaps, waterfall, combo charts, scatter/play-axis visuals)
* **DAX** (KPI cards, waste ratios, expiry risk flags, consumption vs. damage comparisons)
* **Data Modeling** (healthcare inventory, batch quality, cold-chain alerts, and hospital financial schema)

---

*Note: Demonstration/simulated figures are used for portfolio presentation; no real patient or proprietary institutional records are included.*
