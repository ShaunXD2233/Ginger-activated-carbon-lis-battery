# Ginger-activated-carbon-lis-battery
HKUST Final Year Project

---

## 仓库三：生姜衍生分级多孔活性炭在锂硫电池中的应用（HKUST 毕业设计 `ginger-activated-carbon-lis-battery`）

*   **配套图表：** 请将上方生成的 **`fig3_fyp_ginger_lis_battery.png`** 保存至 `diagrams/fig3_fyp_ginger_lis_battery.png`（左图展示不同活化剂与温度下 350 圈充放电循环容量衰减对比，右图揭示比表面积与孔径结构的“构效悖论”及工业化成本降幅）[cite: 92, 101, 105, 116]。
*   **结构化 `README.md`（直接复制）：**

```markdown
# Ginger-Derived Activated Carbon (GAC) as a Sustainable Sulfur Host for Lithium-Sulfur Batteries

## 1. Project Overview
Lithium-sulfur (Li-S) batteries offer a theoretical energy density of **2,600 Wh/kg**, but commercial deployment is limited by the insulating nature of sulfur and the polysulfide shuttle effect. This HKUST Final Year Project (Group P018) valorizes abundant agricultural ginger biomass into porous activated carbon sulfur hosts (`70 wt%` sulfur loading) and systematically correlates synthesis conditions (pyrolysis temperature `400°C` vs. `600°C`, chemical activators $\text{KOH}$ vs. $\text{ZnCl}_2$, and impregnation mass ratios `1:0` to `1:3`) with coin-cell electrochemical stability.

## 2. My Role & Key Contributions
* **End-to-End Material Synthesis:** Managed multi-stage biomass pre-treatment, inert-atmosphere ($N_2$) pre-carbonization, chemical activation ($\text{KOH}$ and $\text{ZnCl}_2$), and high-temperature carbonization (`800°C`) using tube and muffle furnaces.
* **Thermal & Textural Characterization:** Executed **Thermogravimetric Analysis (TGA)** to identify the `200–350°C` hemicellulose/starch devolatilization window (`284°C` dTG peak) and performed **$\text{N}_2$ physisorption (BET/BJH)** analysis at `77 K` to guide electrode sample selection.

## 3. Key Scientific Finding: The Textural Architecture Paradox
![Cycling Performance and Textural Paradox](diagrams/fig3_fyp_ginger_lis_battery.png)

While $\text{KOH}$ activation (`1:1`, Sample `A2`) maximized specific surface area (**`724.95 m²/g`**) with narrow micropores (`2.15 nm`), **$\text{ZnCl}_2$ activation at `400°C` (`1:1`, Sample `AA`)** achieved superior electrochemical durability despite a much lower BET surface area (**`4.38 m²/g`**):
* **Morphological Confinement (SEM):** $\text{ZnCl}_2$ (`1:1`) generated a unique **"muscular" interconnected fibrous network** with hierarchical mesopores/macropores (`29.0–46.24 nm`), accommodating sulfur volumetric expansion (`~80%`) and maintaining continuous conductive pathways.
* **Electrochemical Superiority (`0.5 C`, `1.7–2.8 V`):** Sample `AA` delivered an initial discharge capacity of **`1,580 mAh/g`** (near the `1,675 mAh/g` theoretical limit of sulfur) and retained **`654 mAh/g` after 350 cycles** (**`83.2%` capacity retention** from Cycle 50, Coulombic efficiency **`>95%`**), accompanied by decreasing charge-transfer resistance ($R_{ct}$) in EIS spectra.
* **Techno-Economic Scale-Up (`500 tonnes AC/year`):** Transitioning from lab batch furnaces to continuous rotary kilns with waste-ginger sourcing (`HKD 5–8/kg`), activator crystallization recovery, and VOC heat integration reduces OPEX to **`HKD 35–50/kg`** against a **`HKD 120/kg`** selling price (`HKD 60M/yr` projected revenue).

## 4. Experimental Summary Table

| Sample ID | Synthesis Condition | $S_{\text{BET}}$ ($\text{m}^2/\text{g}$) | Avg. Pore $D_{\text{avg}}$ ($\text{nm}$) | Cycle 1 Capacity ($\text{mAh/g}$) | Cycle 50 ($\text{mAh/g}$) | Cycle 350 ($\text{mAh/g}$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **AA (Optimal)** | `400°C`, $\text{ZnCl}_2$ (`1:1`) | `4.38` | `29.00` | **`1,580`** | **`786`** | **`654`** (`83.2%` ret.) |
| **C** | `400°C`, $\text{KOH}$ (`1:3`) | — | — | `979` | `488` | `549` |
| **DD (Blank)** | `400°C`, Unactivated (`1:0`) | `64.90` | `2.41` | `886` | `478` | `457` |
| **A2** | `600°C`, $\text{KOH}$ (`1:1`) | `724.95` | `2.15` | `1,346` | `562` | `397` |

## 5. Repository Structure
```text
ginger-activated-carbon-lis-battery/
├── README.md
├── data/
│   └── lab_synthesis_bet_cycling_summary.xlsx
├── diagrams/
│   └── fig3_fyp_ginger_lis_battery.png      # Cycling retention & BET pore-size paradox
└── docs/
    ├── FYP_Final_Report_P018.pdf
    └── Work_Plan_HAZOP_Assessment.pdf
