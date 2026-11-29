[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# DIN 743 Shaft Calculation Tool: Free Online Shaft Sizing Calculator & Automated Fatigue Strength Excel Template

<img width="1920" height="790" alt="DIN 743 Shaft Calculation Tool Preview" src="https://github.com/user-attachments/assets/7488196d-f46b-404a-9ee5-adf83da8c83d" />

![Free Edition](https://img.shields.io/badge/Free%20Starter%20Edition-%240%20(Web%20%2B%20Excel)-brightgreen.svg)
![Pro Edition](https://img.shields.io/badge/Pro%20Suite-5--Alloy%20Cost%20Optimizer%20%2B%20Client%20Report-blue.svg)
![Engineering Standard](https://img.shields.io/badge/Standard-DIN%20743%20Fatigue%20Verification-orange.svg)
![Automation](https://img.shields.io/badge/Built--In%20Logic-22%20Material%20%26%20Valve%20Rules-teal.svg)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey.svg)

**Get audit-ready DIN 743 shaft sizing and fatigue verification results in minutes—without memorizing German engineering tables, building fragile spreadsheets from scratch, or buying expensive FEA software.**

The **DIN 743 Shaft Calculation Tool** is a plug-and-play **mechanical shaft fatigue strength analysis tool** and **rotary/valve shaft sizing spreadsheet** built for engineers, CAD designers, and technical decision-makers who need fast, defensible answers they can trust in real design reviews and supplier evaluations.

It automatically calculates **safety factors for combined bending, torsion, and axial loads**, applies **stress concentration factor ($K_t$)** and **notch sensitivity** corrections, and calibrates material endurance limits across **6 valve operating condition classifications**.

**Zero setup. Zero formula dragging. Instant PASS / FAIL clarity.**

- **Start free in your browser** for quick single-shaft checks (no signup, no install).
- **Download the Free Starter Excel Workbook (`$0`)** for offline batch fatigue checks powered by **22 pre-programmed material and valve operating rules**.
- **Need to cut alloy BOM cost and submit a formal client report?** An optional **Pro Commercial Suite (`$29`)** is available on the same download page, adding a **5-Alloy Cost Optimizer (Minimum Safe Diameter)** and a **One-Click Executive Calculation Report**.

> 🌐 **Try Instantly in Your Browser (Free, No Install):**
> [**Launch the Free Online DIN 743 Shaft Sizing & Fatigue Calculator ->**](https://hyvoid.github.io/DIN-743-Shaft-Calculations/)
>
> 📥 **Download the Automated Excel Workbook (`.xlsx`) — Free Starter Edition (`$0`):**
> [**Get the Free DIN 743 Shaft Fatigue & Valve Stem Excel Template ->**](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_hero&utm_campaign=din743_free_starter)

---

## Live Spreadsheet Preview (Inspect Before Downloading)

Want to see the layout, built-in material rules, and structured calculation tabs before grabbing your copy? Explore the read-only preview directly in Google Sheets:

👉 [**Open the Live Spreadsheet Preview on Google Sheets**](https://docs.google.com/spreadsheets/d/1hkUnfBzuRpEWYokyyuTbXEXIKju9FyKF/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)

> **Compatibility Note:** Google Sheets preview may display occasional `#NAME?` warnings due to formula compatibility differences between Google Sheets and Microsoft Excel. This affects the online preview only—the downloadable `.xlsx` workbooks run cleanly with full native automation in **Microsoft Excel Desktop**.

---

## Who This DIN 743 Shaft Sizing & Fatigue Toolkit Is Built For

You do not need a PhD in metallurgy or a `$10,000` simulation license to walk into a design review or supplier meeting with senior-level confidence. This **plug-and-play shaft verification workflow** is built for practical teams who need fast, reliable answers under tight deadlines:

- **Junior Mechanical Engineers & CAD Designers:** Need a ready-to-use **shaft diameter sizing calculator** to verify stepped shafts, fillet radii, grooves, and keyways in SolidWorks, Inventor, or AutoCAD—turning days of deciphering DIN 743 Part 1-3 charts into a 5-minute check.
- **Valve Engineers & Actuator Sizing Specialists:** Need a dedicated **valve stem torque and fatigue spreadsheet** pre-calibrated for **6 valve operating condition classifications** and corrosion-resistant alloys (**Martensitic Stainless Steel, Super Duplex, Nickel Alloys, Titanium Alloys, and AISI 4340**).
- **Pump, Gearbox & Rotating Equipment Practitioners:** Need a repeatable **combined bending and torsion shaft calculation worksheet** to verify cyclic endurance limits, static yield margins, and overload risks without reinventing the math for every project.
- **Technical Buyers, Cost Engineers & QA Reviewers:** Need an accessible **engineering and commercial decision sheet** to audit supplier drawings—catching under-designed shafts before field failure and spotting oversized alloy shafts before they inflate your BOM.

---

## Common Shaft Sizing Pain Points vs. Automated Solutions

| Real-World Sizing Pain Point | Why It Creates Career & Commercial Risk | How This DIN 743 Toolkit Solves It |
| :--- | :--- | :--- |
| **Guessing Shaft Fatigue Safety Factors ($S_f$)** | Rough estimates lead to rejected design reviews, awkward client questions, or field fatigue cracks. | **Free & Pro:** Automatically computes **dynamic fatigue** and **static yield safety factors** against DIN 743 thresholds with clear **PASS / FAIL** flags. |
| **Hard-to-Find Exotic Alloy Data** | Standard carbon steel textbook tables break down in corrosive or high-load valve/shaft applications. | **Free & Pro:** Built-in rules for **Martensitic SS, Super Duplex, Nickel Alloys, Titanium Alloys, and AISI 4340** across **4 tensile strength ($R_m$) brackets**. |
| **Error-Prone Multi-Axial Load Math** | Combining bending moments, torsional shear, and axial forces by hand makes mistakes easy to miss. | **Free & Pro:** Integrated **von Mises equivalent stress engine** combining alternating and mean loads for **bending, torsion, and axial thrust**. |
| **Overlooked Notch, Size & Surface Penalties** | Comparing raw nominal stress directly to catalog values overstates true capacity by 30% to 60%. | **Free & Pro:** Real-time **stress concentration ($K_t$)**, **notch factor ($K_f$)**, **size derating ($K_d$)**, and **5 surface states $\times$ 4 $R_m$ intervals** calibrated for **6 valve duty classes**. |
| **Blind Over-Engineering (15%-35% BOM Waste)** | Checking one alloy at a time leads to oversized diameters or unnecessary upgrades to expensive exotic bar stock. | **Pro Suite:** **5-Alloy Side-by-Side Cost Optimizer** reverse-calculates the **Minimum Safe Diameter** for each alloy and highlights the lowest-cost compliant winner. |
| **Blank-Page Report & English Writing Panic** | Having a number in Excel is not enough when your boss or overseas client wants a formal signed PDF submittal. | **Pro Suite:** **One-Click Executive Report Tab** with Cover Page, Revision Log, Sign-Off Block, and **auto-written formal English engineering conclusions**. |

---

## Compare Editions: Free Web Calculator vs. Free Excel Starter (`$0`) vs. Pro Excel Suite (`$29`)

Start completely free with the browser app or the `$0` Excel Starter Edition—and step up to **Pro** whenever you need multi-alloy BOM cost optimization and boss/client-ready submittals:

| Workflow Dimension | Free Online Web Calculator (`$0`) | Free Excel Starter Edition (`.xlsx`, `$0`) | Pro Excel Commercial Suite (`.xlsx`, `$29`) |
| :--- | :--- | :--- | :--- |
| **Best For** | Instant single-shaft browser checks | **Daily fatigue verification & offline batch sizing** | **BOM cost-reduction pitches & formal client/QA submittals** |
| **22 Built-In Alloy & Valve Rules** | Standard baseline steels | **Included** (Martensitic SS, Super Duplex, Nickel, Titanium, 4340) | **Included** (Full 22-rule engine) |
| **5 Surface States $\times$ 4 $R_m$ Matrix** | Single-point surface input | **Included** (Automated cross-matching) | **Included** (Automated cross-matching) |
| **6 Valve Operating Classifications** | General mechanical loading | **Included** (Pre-calibrated derating) | **Included** (Pre-calibrated derating) |
| **Zero-Formula-Dragging Batch Input** | Single session (resets on refresh) | **Included** (Paste-and-go offline rows) | **Included** (Paste-and-go offline rows) |
| **5-Alloy Cost Optimizer & Min Safe Diameter** | Not included | Not included | **Included** (Input cost/kg -> highlights lowest-cost safe alloy) |
| **One-Click Executive Calculation Report** | Not included | Basic summary printout | **Included** (Cover Page, Revision Log, Sign-Off & Auto-Written English Conclusions) |
| **Price** | **Free (`$0`)** | **Free (`$0`)** | **`$29` One-Time (30-Day Guarantee)** |

---

## Go From Raw Dimensions to a Confident Decision in 4 Steps

You do not need to write Excel formulas or memorize DIN notation to produce clean, defensible calculations:

### Step 1: Test a Quick Single-Shaft Case in the Browser
Open the [**Free Online DIN 743 Shaft Calculator**](https://hyvoid.github.io/DIN-743-Shaft-Calculations/) and enter your shaft diameter ($d$), critical geometry feature (fillet radius, groove, or keyway), and loads to see how geometry drives stress concentration.

### Step 2: Match Your Material Grade & Surface Finish
Select your shaft or valve stem alloy and machining state. The engine automatically evaluates how **tensile strength ($R_m$)**, **yield strength ($R_{p0.2}$)**, and **surface roughness ($R_z$)** determine your true component endurance limit.

### Step 3: Apply Combined Loads & Service Severity
Enter your operating **bending moment**, **torsional torque**, and **axial thrust**, then select the operating severity to get immediate **PASS / FAIL** feedback against DIN 743 criteria.

### Step 4: Move Your Workflow to Excel — Free Starter (`$0`) or Pro Suite (`$29`)
Ready to save your calculations, run offline batch checks across severe-service alloys, or present a cost-optimized calculation package? Grab the Excel workbook from our official product page:

<img width="1920" height="790" alt="Automated DIN 743 Excel Dashboard Preview" src="https://github.com/user-attachments/assets/9ffa110b-aa4a-4650-bfe3-ddd5105abfec" />

- **Free Starter Edition (`$0`):** Gives you the complete **22-rule DIN 743 automated engine** covering **Martensitic Stainless Steel, Super Duplex, Nickel Alloys, Titanium Alloys, and AISI 4340** across **5 surface finish states $\times$ 4 $R_m$ brackets** and **6 valve operating classifications**. Paste your dimensional and load rows—zero formula dragging, instant PASS/FAIL engineering verification.
- **Pro Commercial Suite (`$29`):** Adds the **5-Alloy Side-by-Side Cost Optimizer** (auto reverse-solving the Minimum Safe Diameter per alloy using your per-kg material pricing) and the **One-Click Executive Calculation Report Tab** (Cover Page, Revision Log, Sign-Off Block, and dynamic `IF`-driven formal English conclusion sentences ready for PDF export).

<img width="1920" height="790" alt="22 Pre-Programmed Material and Valve Rules Preview" src="https://github.com/user-attachments/assets/b30e51ae-fade-4f83-8869-7de538238ee4" />

- 📥 [**Download the Free Starter Excel Edition (`$0`) ->**](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_step4_free&utm_campaign=din743_free_starter)
- 🚀 [**Need 5-Alloy Cost Optimization & Client-Ready English Reports? Select the Pro Suite (`$29`) on the Same Page ->**](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_step4_pro&utm_campaign=din743_pro_suite)

---

## The Commercial Logic: Solving Both Safety Risk and Margin Leakage

On paper, shaft calculation looks like pure mechanics. On the job, **DIN 743 verification protects both your technical credibility and your project profit**. Most costly design mistakes fall into two distinct blind spots—here is how our Free and Pro editions tackle each one:

### Blind Spot 1: The "Nominal Stress" Trap — *Solved in the Free Starter Edition (`$0`)*
A common shortcut is comparing raw **nominal stress** directly against a material catalog's fatigue or yield limit.
- **The Engineering Reality:** Keyways, shoulder steps, larger shaft diameters, machined surface roughness, and harsh valve duty cycles routinely cut a component's actual fatigue capacity by **30% to 60%**.
- **The Business Impact:** A shaft that looks "safe" on a simplified check can fracture in service after a few thousand cycles—triggering unplanned downtime, warranty claims, and failed QA audits.

#### Quick Example: Raw Nominal Check vs. Automated DIN 743 Check
- **Naive Nominal Check:** Nominal bending stress of `$185\text{ MPa}$` vs. catalog material fatigue limit of `$210\text{ MPa}$` $\rightarrow$ looks like **PASS**.
- **Automated DIN 743 Check (Free & Pro):** After applying notch sensitivity, size derating, **5-state surface roughness**, and **6-class valve service factors**, the actual allowable endurance limit drops to `$168\text{ MPa}$`.

```text
Naive Check:
185 MPa < 210 MPa  ->  PASS (Hidden Field Failure Risk)

DIN 743 Corrected Check:
185 MPa > 168 MPa  ->  FAIL (Catch & Fix Before Manufacturing)
```

### Blind Spot 2: Blind Over-Engineering & Report Friction — *Solved Automatically in the Pro Suite (`$29`)*
Once a design passes basic strength checks, two workplace bottlenecks still cost engineers margin and hours:

1. **15% to 35% BOM Overspending:** When teams are unsure how different alloys perform across tensile brackets, they add arbitrary "fear margins"—oversizing the shaft diameter (increasing bar stock weight by over 40%) or jumping prematurely from **17-4PH / AISI 4340** to ultra-expensive **Inconel 718 or Titanium**.
   - **How Pro Solves It:** Enter per-kg prices for up to **5 candidate alloys** side by side. The **Cost Optimizer** automatically reverse-solves the **Minimum Safe Diameter** for every alloy and highlights the single **safe, lowest per-shaft cost optimal choice**—giving you concrete numbers to tell your manager or procurement team: *"We met DIN 743 safety criteria and cut per-stem material cost by 22%."*
2. **Blank-Page Report Stress:** Having a calculated safety factor in a spreadsheet cell does not automatically turn into a professional document you can email to a manager or overseas client.
   - **How Pro Solves It:** The **Executive Report Tab** generates a print-to-PDF package complete with Cover Page, Revision Log, Reviewer Sign-Off Block, and **auto-written formal English engineering conclusions** (for example, when `$S_f = 1.38 < 1.50$`, it automatically outputs: *"FAIL: Current design does not meet target safety factor. Recommended action: increase fillet radius or upgrade material grade before manufacturing release."*).

---

## About Theseus Workshop — Plug-and-Play Decision Toolkits

This DIN 743 toolkit is created by **Theseus Workshop**.

We design lightweight, ready-to-use Excel templates and decision calculators for real-world engineering, construction, and industrial business workflows—built specifically for practitioners who want **senior-level structure, fast results, and zero software bloat** without spending weeks building models from scratch.

> **Our Core Design Principle:** Put the right industry rules, validations, and decision outputs in one clean workspace—so you can make high-stakes technical and commercial calls with confidence in minutes.

- 📥 **Start Free (`$0`) or Upgrade to Pro (`$29`):** [**Get the DIN 743 Shaft & Valve Excel Toolkit on Theseus Workshop**](https://www.theseusworkshop.com/l/zjyuhp?utm_source=github&utm_medium=readme_about&utm_campaign=din743_dual_tier)
- 🧰 **Explore More Business & Engineering Decision Toolkits:** Browse our complete library of plug-and-play spreadsheets for **cost estimating, project control, BOQ takeoffs, and industrial TCO analysis** at [**TheseusWorkshop.com**](https://www.theseusworkshop.com?utm_source=github&utm_medium=readme_about_store&utm_campaign=store_discovery).

---

## Explore Other Decision Toolkits in This Series

Looking for the same paste-and-go structure across other commercial and engineering workflows? Check out our companion repositories:

- **[construction-estimating](https://github.com/HyVoid/construction-estimating)** — *What will this construction scope cost under current assumptions?* Standardize tender estimating and turn completed estimates into reusable cost libraries.
- **[aia-construction-cost-tracker-excel](https://github.com/HyVoid/aia-construction-cost-tracker-excel)** — *How do estimates and tracked costs compare through delivery?* Track estimated vs. actual costs using AIA-standard structures.
- **[construction-project-management-excel](https://github.com/HyVoid/construction-project-management-excel)** — *What is our real project financial position after change orders and billing?* Integrate budgets, change orders, progress billing, and cash flow in one control framework.
- **[industrial-energy-tco-calculator](https://github.com/HyVoid/industrial-energy-tco-calculator)** — *Which energy option delivers the lowest true Total Cost of Ownership?* Compare industrial energy sources by normalizing fuel cost, efficiency, capex, and lifecycle costs.
- **[residential-boq-template](https://github.com/HyVoid/residential-boq-template)** — *What will this residential project cost and which divisions are drifting over budget?* Estimate costs from BOQ takeoffs while tracking approved budgets against actual spend.
- **[tunnel-cost-estimator-boq-excel](https://github.com/HyVoid/tunnel-cost-estimator-boq-excel)** — *What will this drill-and-blast tunnel project cost under the assumed cycle?* Estimate excavation, drilling, blasting, support, equipment, and labor into a structured BOQ.
- **[Foundation-Quantity-Takeoff-BBS-BOQ-Cost-Estimation-Excel-Toolkit](https://github.com/HyVoid/Foundation-Quantity-Takeoff-BBS-BOQ-Cost-Estimation-Excel-Toolkit)** — *Can I trace every foundation bid number back to measured dimensions?* Automate concrete volumes, formwork, earthwork, bar bending schedules (BBS), and BOQ pricing.

👉 [**Browse All Ready-to-Use Toolkits at TheseusWorkshop.com**](https://www.theseusworkshop.com/)

---

## Questions, Feedback & Product Updates

We actively improve this toolkit based on real-world DIN 743 shaft sizing, combined-load fatigue, and material/notch workflows:

- **Questions & workflow fit:** [Ask about shaft geometry, load cases, bending/torsion/axial inputs, material rules, notch sensitivity, or operating classifications](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Feature ideas & requests:** [Suggest new shaft geometries, alloy records, operating cases, or report views](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a technical bug:** [Submit an issue via the DIN-743-Shaft-Calculations bug report form](https://github.com/HyVoid/DIN-743-Shaft-Calculations/issues/new?template=bug-report.yml)
- **Release notes & updates:** [Follow maintenance and improvement logs](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

> **Privacy & Reproducibility Note:** Please do not post confidential customer drawings, proprietary CAD files, supplier reports, or unpublished product specs in public threads. Share simplified geometry and synthetic load values with the smallest reproducible example (worksheet name, input cell, expected vs. actual result), and specify whether the issue occurred in the browser app, Google Sheets preview, Free Starter workbook, or Pro Suite workbook. Public discussions do not constitute a formal stamped engineering design review.

---

## Technical Details & Calculation Architecture

<details>
<summary><strong>Click to expand:</strong> Workbook Architecture, 3 Classic Engineering Traps, Worked Valve Stem Example, Formulas & Validation Rules (For Technical Reviewers)</summary>

---

### Workbook Architecture

| Sheet | Edition | Purpose |
| :--- | :--- | :--- |
| `GUIDE` | Free & Pro | Usage instructions, scope, version control, disclaimer |
| `INPUT` | Free & Pro | Single editable entry point with built-in input validation |
| `REFERENCE` | Free & Pro | Protected material database and DIN 743 lookup parameters |
| `CALCULATION` | Free & Pro | Protected calculation engine (prevents accidental formula overwrite) |
| `RESULTS` | Free & Pro | Safety factor dashboard and automated PASS / FAIL evaluation |
| `REPORT` | Free | Standardized basic calculation summary output |
| `COST OPTIMIZER` | **Pro Only** | 5-alloy side-by-side comparison, Minimum Safe Diameter solver & lowest-cost highlight |
| `EXECUTIVE REPORT` | **Pro Only** | Client-ready PDF package with Cover Page, Revision Log, Sign-Off & auto-written English conclusions |

#### Clean One-Way Data Flow

```text
GUIDE -> INPUT -> REFERENCE -> CALCULATION -> RESULTS -> REPORT / COST OPTIMIZER & EXECUTIVE REPORT (Pro)
```

- Input validation runs directly on `INPUT`.
- All outputs reference `CALCULATION` exclusively—zero circular references permitted.

---

### Three Traps That Catch Even Experienced Mechanical Engineers

#### Trap 1: Comparing Nominal Stress Directly to Material Fatigue Limits
- **Faulty Decision:** `$185\text{ MPa} < 210\text{ MPa} \rightarrow \text{PASS}$`
- **Why It Fails:** Catalog endurance limits must be corrected for size ($K_d$), surface ($K_F$), and notch effects ($\beta$):

$$\sigma_{WK} = \frac{\sigma_W \cdot K_d \cdot K_F}{\beta}$$

- **Corrected Outcome:** Corrected component endurance limit drops to `$168\text{ MPa}$`. Since `$185\text{ MPa} > 168\text{ MPa}$`, the true result is **FAIL**.

<details>
<summary>Excel Formula Reference</summary>

```excel
=(Sigma_W * Kd * KF) / Beta
```

</details>

#### Trap 2: Underestimating Geometry & Fillet Radius Effects
- **Faulty Assumption:** Small changes in shoulder fillets or grooves have negligible impact.
- **Corrected Approach:** Convert geometric stress concentration ($\alpha$) into fatigue notch factor ($\beta$) via notch sensitivity ($q$):

$$\beta = 1 + q \cdot (\alpha - 1)$$

- **Outcome:** Increasing a fillet radius often improves fatigue safety far more cost-effectively than upgrading the entire shaft alloy.

<details>
<summary>Excel Formula Reference</summary>

```excel
=1 + q*(Alpha - 1)
```

</details>

#### Trap 3: Evaluating Bending and Torsion Independently
- **Faulty Assumption:** If bending safety ($S_b$) and torsion safety ($S_t$) each pass individually, the shaft is safe.
- **Corrected Approach:** Evaluate combined multi-axial fatigue safety:

$$S = \frac{S_b \cdot S_t}{\sqrt{S_b^2 + S_t^2}}$$

- **Outcome:** Two individually passing load cases frequently result in a **combined FAIL** under simultaneous loading.

<details>
<summary>Excel Formula Reference</summary>

```excel
=(Sb * St) / SQRT(Sb^2 + St^2)
```

</details>

---

### Worked Example Scenario (17-4PH Valve Stem)

| Parameter | Value |
| :--- | ---: |
| Material | 17-4PH |
| Shaft Diameter ($d$) | `$40\text{ mm}$` |
| Fillet Radius ($r$) | `$2\text{ mm}$` |
| Bending Moment ($M_b$) | `$450,000\text{ N}\cdot\text{mm}$` |
| Torque ($T$) | `$180,000\text{ N}\cdot\text{mm}$` |
| Service Factor ($K_A$) | `$1.25$` |
| Required Safety Factor ($S_{\min}$) | `$1.50$` |

**Intermediate Section & Nominal Stress Calculations:**

$$W_b = \frac{\pi d^3}{32}, \quad W_p = \frac{\pi d^3}{16}$$

$$\sigma_b = \frac{M_b \cdot K_A}{W_b}, \quad \tau_t = \frac{T \cdot K_A}{W_p}$$

After applying notch sensitivity, geometry corrections, size effects, and surface influence factors:

- **Calculated Combined Safety Factor:** `$S = 1.38$`
- **Requirement:** `$S \ge 1.50$`
- **Result:** **FAIL** (`$1.38 < 1.50$`)
- **Actionable Recommendation:** Increase shaft diameter, enlarge fillet radius, reduce applied loads, or re-evaluate material grade before releasing to manufacturing.

---

### Core Formula Reference

<details>
<summary>Section Properties</summary>

```excel
Wp = PI()*(d^3)/16
Wb = PI()*(d^3)/32
```

Calculates torsional and bending section moduli for solid circular shafts.

</details>

<details>
<summary>Nominal Stress</summary>

```excel
Sigma_b = (Mb * KA) / Wb
Tau_t   = (T * KA) / Wp
```

Calculates application-factor-adjusted nominal bending and torsional stresses.

</details>

<details>
<summary>Notch Effects</summary>

```excel
Beta = 1 + q * (Alpha - 1)
```

Converts geometric stress concentration into effective fatigue notch impact.

</details>

<details>
<summary>Corrected Endurance Limits</summary>

```excel
Sigma_WK = (Sigma_W * Kd * KF) / Beta
Tau_WK   = (Tau_W * Kd * KF) / Beta
```

Determines actual component-level fatigue strength.

</details>

<details>
<summary>Combined Safety Factor</summary>

```excel
S = (Sb * St) / SQRT(Sb^2 + St^2)
```

Evaluates final combined bending + torsion fatigue acceptability.

</details>

---

### Built-In Input Validation Rules

| Field | Validation Rule | Error Behavior |
| :--- | :--- | :--- |
| Project Name | Required | Prevents incomplete report generation |
| Material ID | Must exist in library | Rejects invalid material entry |
| Diameter ($d$) | `$> 0$` | Validation warning |
| Fillet Radius ($r$) | `$0 < r < d$` | Validation warning |
| Bending Moment ($M_b$) | `$\ge 0$` | Rejects negative input |
| Torque ($T$) | `$\ge 0$` | Rejects negative input |
| Service Factor ($K_A$) | `$1.00 - 3.00$` | Prevents out-of-range entry |
| Minimum Safety Factor | `$1.20 - 5.00$` | Prevents out-of-range entry |
| Reference Data | Admin controlled | Hidden and protected |
| Calculation Engine | Read-only | Prevents accidental formula overwrite |

</details>

---

## License

This project is licensed under the **Apache License 2.0**.

You are free to use, modify, and distribute this work in accordance with the terms of the Apache License 2.0.
