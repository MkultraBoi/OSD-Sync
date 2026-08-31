# 🚀 OSD Sync: Dynamic Production Adherence, Capacity & Labor Intelligence System

An automated, shift-aware data pipeline and executive command center built to transform unstandardized, static Excel manufacturing plans into dynamic schedule adherence, capacity tracking, machine downtime analytics, and labor ROI optimization across Oral Solid Dosage (OSD) pharmaceutical manufacturing.

---

## 📸 Executive Dashboard Preview
<img width="1121" height="858" alt="Dashboard The Executive Summary" src="https://github.com/user-attachments/assets/a48d300d-57d5-47ab-9eae-743fcd9e0ec3" />


---

## 🎯 Executive Summary & Operational Scope

In pharmaceutical OSD manufacturing, legacy weekly schedules rely on wide, horizontal multi-row Excel matrices across separate operational silos (Granulation, Compression, Coating, Encapsulation). This setup created severe scheduling blind spots, unrecorded downstream delays, and manual reporting overhead.

**OSD Sync** addresses this by automating data extraction via Python ETL, constructing a relational Star Schema, and executing an autonomous Root Cause Analysis (RCA) engine directly in DAX.

### Key Operational Capabilities
* **Continuous Shift Synchronization:** 12-hour continuous shift coverage (08:00–20:00 & 20:00–08:00) with non-working Sunday wrap logic.
* **Cascading Priority Logic:** Autonomous equipment clash detection ("Ousting"), line balancing, and downstream delay synchronization.
* **Machine Health Analytics (MBD):** 80/20 Pareto downtime analysis isolating breakdown events from planned changeover windows.
* **Capacity & Labor ROI:** Volume velocity (KGs/Hr) tracking alongside Overtime (OT) dependency and shift headcount balancing.

<img width="1212" height="831" alt="gantt chart" src="https://github.com/user-attachments/assets/78823e3e-9743-4d88-ac38-374448c12efa" />

---

## 🏗️ Technical Architecture & Pipeline Flow

[ Unstandardized Excel Plans ] (Granulation / Compression / Coating / Encapsulation) │ 
							▼ 
[ Python ETL Engine (Pandas/NumPy) ] ──► Unpivot 3-Row Blocks & Dynamic Mapping │ 
							▼ 
[ Relational Data Model (Star Schema) ] (Fact_Production, Dim_Equipment, Dim_Calendar, Fact_Labor) │ 
							▼ 
[ DAX Logic & RCA Engine ] ──► Auto-Ousting, Delay Traversal & Early Completion │ 
							▼ 
[ Power BI Visual Command Center ] ──► Dynamic Matrix, Gantt Flow & Executive KPIs


---

<img width="1387" height="840" alt="mbd DASHBOARD" src="https://github.com/user-attachments/assets/5dc32cc3-963f-4228-8827-1680ed709df3" />

<img width="1754" height="881" alt="pareto chart" src="https://github.com/user-attachments/assets/f94a7da4-2655-4e56-90de-48dd77c53eb3" />


## 🛠️ Phase-by-Phase Technical Execution

### 1. Data Architecture & ETL Automation (Python & Pandas)
* **Solving Data Layout Bottlenecks:** Legacy master plans tracked operations across horizontal calendar grids with merged 3-row blocks (Product Name, Dosage Type, Batch ID) per machine.
* **Automated Parsing:** Developed a dynamic Python parsing pipeline using `pandas` and regular expressions (`re`) to unpivot wide layout matrices into a structured vertical Fact Table (`Fact_Production`).
* **Dynamic Equipment Mapping:** Implemented a lookup dictionary (`equipment_map`) to dynamically categorize equipment (e.g., *Sejong Vantix*, *Romaco Coater*, *NJP-1200*) into standard OSD operational sections.

### 2. Cascading Priority & RCA Engine (DAX Logic Engine)
* **Predictive Conflict Resolution ("Ousting"):** Solved floor equipment double-booking. When two batches are scheduled on the same machine on the same day and one is marked "In Process," DAX dynamically flags the competing batch as **Ousted**.
* **Downstream Delay Synchronization:** Programmed recursive batch lineage checks (`WasBatchOustedAnywhere`). If a batch stalls during Granulation on Monday, downstream steps (Compression, Coating) automatically inherit an **Ousted Upstream** or **Inherited Delay** status.
* **Autonomous Root Cause Analysis (RCA):** Differentiates operational failures from downstream victims. The system highlights a bright red **Delayed** flag *only* on the exact machine where an operator logged a variance code (e.g., *QA Hold*, *RH out of limits*), tagging downstream steps in orange/grey.

### 3. Multi-Dimensional Analytics & KPIs
* **Machine Breakdown (MBD) Analytics:** Isolated active downtime hours from routine washing/setup windows, surfacing an 80/20 Pareto chart demonstrating that over 80% of lost floor hours stemmed from top recurring variance categories.
* **Capacity Utilization Rate (CUR):** Multi-stage volume tracking (KGs/Hr and Units/Hr) across processing routes to identify low-yield products consuming high machine hours.
* **Labor & Overtime Intelligence:** Evaluated Day vs. Night worker ratios, Overtime Dependency %, operator fatigue indicators, and OT ROI (verifying if OT spend yielded proportional volume growth).

---

<img width="1434" height="849" alt="cur" src="https://github.com/user-attachments/assets/098df686-1356-4e0d-98ec-47af704fae15" />


## 📈 Key Results & Operational Impact

| Operational Metric | Legacy Manual Process | OSD Sync Automated Platform |
| :--- | :--- | :--- |
| **Schedule Prep Time** | 4–6 Hours / Week (Manual Copy-Paste) | **< 30 Seconds** (Automated Refresh Pipeline) |
| **Conflict Resolution** | Verbal / Post-Failure Finger Pointing | **Automated Real-Time "Ousting" & RCA** |
| **Downstream Visibility** | Low (Idle downstream machines) | **Proactive Line Balancing & Queue Shift** |
| **Shift Handover** | Information Loss Between Day/Night Shifts | **Continuous 12-hr Handovers** |
