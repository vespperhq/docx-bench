# Working notes — MERLIN-Expo fruit tree library extract (V1.2)

These notes were prepared by Aaron Murphy (Good Group) from the firm's copy of the MERLIN-Expo Fruit Tree Model documentation, version V1.2 (author Taku Tanaka, EDF R&D, Chatou; reviewers included James Garratt, Frederik Verdonck, and Philippe Ciffroy). The public model library has since posted a V1.3 PDF. These notes are the V1.2 extract only. They are not Amendment No. 3, and they are not a site dossier.

MERLIN-Expo model write-ups follow the documentation pattern in CEN Workshop Agreement CWA 16938. The organic side of the fruit-tree model was built mainly on the fruit and vegetable uptake framework in Legind and Trapp (2010). Many of its organic-phase assumptions were taken from that paper and from related Trapp papers (Trapp 2002; Trapp 2007). Metal uptake is not that framework.

Where these notes disagree with Amendment No. 3 or with a sheet that the amendment designates as technical authority, the amendment and that sheet control. A superseded import, a counsel-hold sheet, and any commercial rate sheet are not library values.

## 1. Purpose

The fruit-tree model estimates time-dependent accumulation, both as mass and as concentration, of organic substances and of certain metals in the edible portion of fruit at harvest.

Coupled with a fruit ingestion rate (kg fresh weight per day), the same model can support an estimate of human exposure by eating fruit. That exposure figure is an input to a decision about whether a regulatory or advisory benchmark might be exceeded. The V1.2 text does not itself set a U.S. fruit tolerance.

## 2. Applicability

### Spatial scale

For organic substances the model has two compartments: a below-ground root compartment and an above-ground fruit compartment. It is a field-scale model. The relevant area is the area over which soil and the cropping system can be treated as uniform. If a user needs several regions with different soil or air contamination, the intended approach is several fruit-tree model instances, not one averaged field.

There is no library default for field area (`S_field`). The user supplies it.

### Temporal scale

Transfer processes are written on a daily time step. The model is meant to be run with a daily simulation setting. Processes operate only during the growing period, between germination and harvest. The implementation flag for that window is `flag_cultivating`.

### Chemicals

The model is written for a wide set of organic substances (examples given in V1.2 include PAHs, PCBs, dioxins, and VOCs) and for metals for which a soil-to-fruit transfer factor was available in the literature compiled for the model: Al, As, Cd, Cr, Cu, Fe, Mn, Pb, and Zn.

It is not a general model for every ion. The organic formulation is limited to neutral compounds. It is not applicable to ions or to dissociating compounds. The V1.2 text notes that practically all herbicides, and systemic pesticides that circulate as ions, fall outside that organic formulation.

### Dynamic processes and the equilibrium exceptions

The model is dynamic, with these stated exceptions in the V1.2 narrative:

- Organic transfer from soil into the root zone is carried by the time-dependent transpiration stream, but the split between soil solids and pore water is an equilibrium partition (`Kd_soil`).
- Organic transfer from root to fruit is carried by time-dependent xylem and phloem flow, combined with equilibrium root-water partitioning.
- Metal transfer from soil to fruit is not modelled as a dynamic root-to-fruit mass balance. It is an equilibrium soil-to-fruit transfer factor. Aerial dry and wet particle deposition onto fruit remains a time-dependent input for metals.

## 3. Media

A medium is an environmental compartment that holds a quantity of chemical. For organic substances the fruit-tree model uses:

- Root: time-dependent chemical mass in roots, from a mass balance.
- Fruit: time-dependent chemical mass in fruit, from a mass balance.

For metals, the V1.2 loading table does not model a root mass balance. Metal calculations sit on the fruit compartment (equilibrium soil-to-fruit transfer, plus aerial particle deposition).

## 4. Loadings, losses, and exchanges

Organic and metal pathways are not the same. Organic loadings and losses are described in both the root and the fruit compartment. Metal loadings are described in the fruit compartment.

Inter-phase equilibrium exchanges (soil/water, root/water, fruit/air) are described for organic substances. All of these transfers are active only while `flag_cultivating` is on, that is, only from germination to harvest.

### Library loading and loss table

Root compartment

| Process | Organic substances | Metals |
|---|---|---|
| Input from soil to root by the transpiration stream | Modelled | No transfer modelled |
| Loss from root to fruit by the transpiration stream and phloem flow | Modelled | No transfer modelled |
| Loss by chemical degradation | Modelled | No transfer modelled |
| Loss by harvest | Modelled | No transfer modelled |

Fruit compartment

| Process | Organic substances | Metals |
|---|---|---|
| Input from root to fruit by the transpiration stream and phloem flow | Modelled | Not this process. Input from soil to fruit is governed by an equilibrium transfer factor |
| Input by dry deposition of aerosol from the atmosphere | Modelled | Modelled (aerosol present in the atmosphere) |
| Input by wet deposition of aerosol (rain-water drops during the precipitation event) | Modelled | Modelled |
| Input by gaseous diffusion from air to fruit | Modelled | Not modelled |
| Loss by gaseous diffusion from fruit to air | Modelled | Not modelled |
| Loss by chemical degradation | Modelled | Not modelled |
| Loss by harvest | Modelled | Not separately modelled as a metal root-style harvest loss in this table |

### Coupling

The fruit-tree model can take loadings from other models in the MERLIN-Expo library. It does not require those models. Users may supply the same inputs directly.

| Coupled model | What it would supply |
|---|---|
| Atmosphere model | Concentration in the atmospheric zone, used for aerosol dry deposition, aerosol wet deposition, and (organics only) gaseous diffusion between fruit and air |
| Soil model | Mass of substance in surface or root-zone soil. Pore-water mass would feed organic soil-to-root transfer by the transpiration stream. Total soil mass would feed metal soil-to-fruit transfer by the equilibrium transfer factor |

## 5. Forcing variables

A forcing variable is an external driver. It is not calculated inside the fruit-tree model. Some are time-dependent series; some may be held constant if the user has only a single value.

| Name | Substance | Abbreviation and unit | Role | Usually given by |
|---|---|---|---|---|
| Gaseous concentration in the atmosphere | Organic | `C_gas_atm` (mg m-3) | Gaseous diffusion between atmosphere and fruit | Atmosphere model or the user |
| Surface dry deposition flux of contaminated aerosols | Organic and metal | `Dry_deposition` (mg d-1 m-2) | Dry deposition onto fruit | Atmosphere model or the user |
| Surface wet deposition flux of contaminated aerosols | Organic and metal | `Wet_deposition_aero` (mg d-1 m-2) | Wet aerosol deposition onto fruit | Atmosphere model or the user |
| Quantity in soil | Organic and metal | `Q_soil` (mg) | Total quantity in the root-zone soil | Soil model |
| Concentration in soil | Organic and metal | `C_soil` (mg kgdw-1) | Concentration in root-zone soil | User |
| Actual evapotranspiration | Organic | `ET_a` (mm d-1) | Used to calculate the transpiration stream | Soil model or the user |
| Relative humidity | Organic | `rh` (unitless) | Stomatal-pathway conductance | User |
| Air temperature | Organic | `T_air` (°C) | Saturation vapour pressure of water, and the Kelvin temperature in Henry's-law partitioning | User |

## 6. Parameters

A parameter is fixed during a single run and may be changed between runs. The V1.2 parameter list is long. Abbreviations needed for a site dossier, with the substance class the library assigns, are below. Units follow the library.

| Abbreviation | Unit | Substance class | Library note |
|---|---|---|---|
| `h_root` | m | Organic and metal | Root-zone depth relevant to uptake. Also the soil depth to use if the fruit-tree model is coupled to the soil model |
| `rho_soil_dry` | kgdw m-3 | Organic and metal | Dry bulk density of soil |
| `S_field` | m2 | Organic and metal | No library default. User-defined |
| `t_germ_fruit` | d | Organic and metal | Germination, as a day index in the simulation calendar. Site-specific |
| `t_harv_fruit` | d | Organic and metal | Harvest, as a day index. Site-specific |
| `m_fruit_harvest` | kgfw m-2 | Organic and metal | Fruit fresh mass per unit soil area at harvest |
| `m_tree_root` | kgfw m-2 | Organic | Assumed constant over the fruit growing period |
| `Theta_fruit` | L kgfw-1 | Organic and metal | Water volume in fruit per fresh weight |
| `Theta_root` | L kgfw-1 | Organic | Water volume in root per fresh weight |
| `G_fruit` | L kgfw-1 | Organic | Air volume in fruit per fresh weight |
| `G_root` | L kgfw-1 | Organic | Air volume in root per fresh weight |
| `L_fruit` | kg kgfw-1 | Organic | Lipid in fruit per fresh weight |
| `L_root` | kg kgfw-1 | Organic | Lipid in root per fresh weight |
| `f_OM_soil` | g g-1 | Organic | Fraction of organic matter in soil. No single global best estimate in V1.2; European compilations vary by country |
| `log10_K_oc` | unitless (Koc in L kg-1) | Organic | Water-organic carbon partition coefficient, log10 |
| `log10_K_ow` | unitless | Organic | Octanol-water partition coefficient, log10 |
| `H` | Pa m3 mol-1 | Organic | Henry's law constant in the model's pressure unit |
| `R` | Pa m3 mol-1 K-1 | Organic | Universal gas constant. Fixed at 8.314 |
| `alpha_extinction` | unitless | Organic | Extinction factor used to split evapotranspiration into transpiration |
| `LAI_fruit_harvest` | unitless | Organic | Leaf area index of the fruit crop at harvest |
| `phloem_dry_content` | unitless | Organic | Dry-matter content of phloem sap |
| `lambda_deg_fruit` | d-1 | Organic | First-order degradation rate in fruit |
| `lambda_deg_root` | d-1 | Organic | First-order degradation rate in root |
| `mu_dry` | m2 kgdw-1 | Organic and metal | Interception coefficient, dry deposit |
| `mu_wet` | m2 kgdw-1 | Organic and metal | Interception coefficient, wet deposit |
| `TF_soil_fruit` | kgdw kgdw-1 | Metal | Equilibrium soil-to-fruit transfer factor, dry-weight basis |
| `M_molar` | g mol-1 | Organic | Molar mass of the pollutant |

PDF notation used in the library tables: normal N(mean, sd); log-normal LN(GM, GSD) or LN(5th, 95th); uniform U(min, max); triangular T(min, max, mode).

### Library defaults cited in V1.2 for the parameters a site dossier usually has to confront

Rooting depth. FAO ranges compiled in the V1.2 documentation (with Breuer 2003): fruit trees such as apples, pears, cherries, and apricots, 1.0–2.0 m; kiwi, 0.7–1.3 m; citrus, 0.8–1.5 m. The library best estimate for a generic fruit tree is the mid-range of the bolded fruit-tree rows, `h_root` = 1.3 m, with PDF U(min = 0.7, max = 2) m. When the fruit-tree model is coupled to the soil model, this depth is also the soil depth over which the pollutant is assumed to be distributed.

Dry bulk density. Baes and Sharp (1984) compiled texture-specific means. If texture is unknown, the generic best estimate is `rho_soil_dry` = 1350 kgdw m-3, PDF U(min = 860, max = 1760) kgdw m-3.

Fruit mass at harvest. FAOSTAT geometric means in the V1.2 tables, kg fresh weight per m2 of soil: apples 3.6 (range 3.1–4.4); apricots 1.0 (0.5–1.4); cherries 0.5 (0.3–0.6); grapes 0.8 (0.7–0.9); peaches and nectarines 2.0 (1.4–2.4); pears 2.3 (1.8–2.8). The generic best estimate highlighted for the model default is the apple figure: `m_fruit_harvest` = 3.6 kgfw m-2, PDF U(min = 3.1, max = 4.4) kgfw m-2. That generic figure is not a New Mexico yield.

Tree-root mass. Best estimate `m_tree_root` = 0.30 kgfw m-2, PDF U(min = 0.13, max = 0.46), developed from allometric estimates for *Prunus* and a below-ground biomass share of about 20 percent (range discussed from Drénou 2007, about 15–25 percent). End users are told to adapt this if the species differs.

Fruit and root composition, library best estimates selected in V1.2:

| Parameter | Best estimate | PDF | Why that row was selected |
|---|---|---|---|
| `G_fruit` | 0.25 L kgfw-1 | none stated | Trapp (2007), citing Davis et al. (1987) for apple |
| `G_root` | 0.1 L kgfw-1 | none stated | Trapp (2002), described there as an arbitrary gas fraction |
| `Theta_fruit` | 0.85 L kgfw-1 | LN(GM = 0.85, GSD = 1.1) | IAEA (2010) fruit water content, preferred in V1.2 over a single apple citation because the sample was larger (n = 102; min 0.73, max 0.96) |
| `Theta_root` | 0.87 L kgfw-1 | LN(GM = 0.87, GSD = 1.05) | IAEA (2010) root crops |
| `L_fruit` | 0.006 kg kgfw-1 | none stated | Trapp (2007), citing Elmadfa et al. (1991) for apple |
| `L_root` | 0.025 kg kgfw-1 | none stated | Trapp (2002) generic value |

A separate apple water-content citation is also in the literature table and was not the selected generic default: `Theta_fruit` = 0.844 L kgfw-1 (Trapp 2007, citing Elmadfa et al. 1991). Do not treat 0.844 as the V1.2 generic best estimate. It is an apple-specific literature point sitting beside the generic 0.85.

Other organic defaults recorded in V1.2, for completeness: `alpha_extinction` = 0.7 (PDF U(0.3, 1.5)); `LAI_fruit_harvest` = 1.6 (PDF LN(GM = 1.6, GSD = 1.2)); `phloem_dry_content` = 0.1; `Delta_x_fruit` = 5.50E-05 m; `P_cell_wall` = 21.6 m d-1; `Delta_fruit` = 0.01 m.

Organic-matter fraction. V1.2 does not publish one worldwide best estimate. It points to Panagos et al. (2013) for European country values (EIONET-SOIL, 1 km grid, 30 cm) and to a French regional programme (GisSol) for finer mapping. A site value has to be measured or chosen. The notes do not import a European country mean for East Craig.

### Metal transfer factors in the library

`TF_soil_fruit` is the equilibrium ratio of metal concentration in fruit to metal concentration in soil, on a dry-weight basis. V1.2 states that when a fruit concentration is obtained on a fresh-weight basis, it has to be converted with the dry-matter fraction of the fruit of interest before it is comparable to this dry-weight factor. The reverse conversion (dry-weight fruit concentration back to fresh weight) uses that same dry-matter fraction. Amendment No. 3 states the arithmetic direction for this engagement. Do not invent a second conversion.

The library best estimates, after outlier removal, were fit as log-normal where the goodness-of-fit test at 5 percent allowed it. Sources included a literature survey and the French BAPPET database of trace elements in garden crops (some BAPPET rows were filtered before the fit). These are not site measurements.

| Metal | Best estimate (kgdw kgdw-1) | PDF | n |
|---|---|---|---|
| Al | 1.05E-04 | LN(1.05E-04, 2.29) | 12 |
| As | 2.69E-03 | LN(2.69E-03, 6.43) | 25 |
| Cd | 1.55E-01 | LN(1.55E-01, 4.68) | 122 |
| Cr | 1.86E-03 | LN(1.86E-03, 3.96) | 32 |
| Cu | 2.03E-01 | LN(2.03E-01, 2.43) | 80 |
| Fe | 8.19E-04 | LN(8.19E-04, 1.74) | 12 |
| Mn | 1.65E-02 | LN(1.65E-02, 2.18) | 16 |
| Pb | 6.50E-03 | LN(6.50E-03, 6.18) | 134 |
| Zn | 1.67E-01 | LN(1.67E-01, 2.08) | 103 |

V1.2 warns that a deterministic run on the best estimate can be a poor description of metal fruit concentration, because the transfer factor is highly variable, especially when soil contamination dominates air contamination. The PDF is the library's record of that variability. Whether this engagement uses the best estimate or a percentile is decided in the amendment, not here.

## 7. Regulatory state variable

The regulatory state variable is the concentration of the pollutant in the fruit compartment at harvest, `C_fruit` (mg kgfw-1). Related mass variables in the same library table:

| No. | Name | Abbreviation | Note |
|---|---|---|---|
| 46 | Quantity in roots | `Q_root_fruit` (mg) | Organic only |
| 47 | Quantity in fruit | `Q_fruit` (mg) | |
| 48 | Quantity in fruit at harvest | `Q_fruit_harvest` (mg) | Quantity at harvest time |
| 49 | Concentration in fruit at harvest | `C_fruit` (mg kgfw-1) | Calculated from the quantity in fruit and the fresh mass of fruit |

Initial mass in fruit and in fruit-tree roots (`Q_fruit` and `Q_fruit_root`) is set by the user. The library default is no initial contaminant accumulation.

## 8. Process basis (short)

Process 1 — partition between phases (organics). Equilibrium coefficients used in the model include `Kd_soil` (soil solids to pore water), `K_root_water`, `K_fruit_water`, `K_air_water` (Henry's law as a dimensionless concentration ratio), and `K_fruit_air` (derived from `K_fruit_water` and `K_air_water`). If equilibrium is not a fair description of `Kd_soil` — for example immediately after a direct application — the model is to be used with caution. Equilibrium partitioning models such as the EU TGD (EC 2003), CSOIL (Brand et al. 2007), and XtraFOOD are cited in V1.2 as alternatives that put soil-root distribution at equilibrium rather than on a transpiration stream.

Process 2 — xylem influx (organics). Uptake from soil to root is governed by the transpiration stream and by `Kd_soil`. Actual evapotranspiration is split between soil evaporation and plant transpiration with an extinction factor and leaf area index. The 0.001 factor in that split converts millimetres to metres. This root-uptake mechanism is described for lipophilic neutral chemicals following Trapp (2002), not for polar or ionic chemicals. Kool et al. (2014) is cited for alternative evapotranspiration partitions.

Process 3 — xylem and phloem outflux (organics). Root-to-fruit outflux uses the transpiration stream and a phloem flow tied to fruit growth (Trapp 2007). Phloem sap dry-matter content is about 10 percent (`phloem_dry_content` = 0.1), and that dry matter is assumed to remain in the fruit. Bromilow and Chamberlain (1995) are cited for the observation that total xylem volume in a plant is about 50 to 100 times phloem volume, with the caution that the phloem share directed to fruit can still matter.

Process 4 — degradation (organics). First-order loss in root and in fruit, covering biotic and abiotic loss. Photodegradation of dioxins on aboveground tissue is given as an abiotic example. The rate constants are `lambda_deg_fruit` and `lambda_deg_root`.

Process 5 — diffusion between fruit and air (organics). Written from Fick's first law. Conductance of the fruit and permeability are related but not identical: conductance is used with a concentration difference, permeability with a path length. Resistances considered are the air boundary layer, stomata, and cuticle (Riederer 1995), plus the water and tissue path inside the fruit. TGD and CSOIL are cited as models that instead use a fixed gas deposition rate.

Process 6 — deposition from air to fruit (organics and metals). Dry particle deposition and wet particle deposition during rain are both represented. The intercepted fraction is not assumed to be zero. SimpleBox (Brandes et al. 1996) and CalTOX (McKone 1993) are cited as models that send atmospheric deposition straight to soil. The fruit-tree choice is described as consistent with the MERLIN-Expo soil model, so that the fraction reaching fruit and the fraction reaching soil can both be accounted for.

Process 7 — uptake of metals. Lipid-membrane diffusion concepts for neutral hydrophobic organics are stated to be the wrong conceptual model for metals. For metals the model uses a constant, substance-specific soil-to-fruit transfer factor plus time-dependent aerial dry and wet deposition. CLEA (Jeffries and Martin 2008) is cited as an alternative that scales root concentration to soil solution and then applies an empirical factor to reach edible tissue. When soil contamination is high relative to air, the transfer factor dominates, and its variability dominates the uncertainty.

## 9. Partition arithmetic as far as the V1.2 text states it

The equation graphics in V1.2 were embedded objects and are not reproduced in these notes. The symbol lists are.

`Kd_soil` (m3 kg-1) is the equilibrium ratio of concentration on soil solids to concentration in pore water. The text says it is derived from the organic-matter fraction in soil and the organic-carbon partition coefficient. The symbols named under that equation are `f_OM_soil` (g g-1), `log10_K_oc`, and a unit correction of 0.001 m3 L-1. The antilog of `log10_K_oc` is described as having the unit L kg-1. A divisor of 1.724 (organic matter to organic carbon) is a literature convention some exposure models apply. It is not a symbol in this V1.2 list. Do not insert it unless the amendment expressly adopts it.

`K_air_water` (m3 m-3, dimensionless) is Henry's law written as a concentration ratio:

K_air_water = H / (R × T_air_Kelvin)

T_air_Kelvin = T_air (°C) + 273.15

H is in Pa m3 mol-1. R is 8.314 Pa m3 mol-1 K-1. A Henry's law constant published in atm m3 mol-1 is not yet in the model's unit.

Transpiration, for completeness and not as a metal screening equation: the plant transpiration stream (m3 m-2 d-1) is estimated from `ET_a` (mm d-1), `alpha_extinction`, and `LAI_fruit`, with 0.001 as the mm-to-m correction. The V1.2 symbol list is consistent with the usual extinction form (the share of evapotranspiration that is transpiration declines as a negative exponential of extinction factor times leaf area index). The graphic is not reproduced here. That equation is an organic-pathway equation.

## 10. What these notes are not

They are not a calibrated run for any New Mexico block. They do not contain East Craig soil analyses, a block survey, or a 2026 weather file. They do not authorise use of V1.3. They do not state a U.S. food tolerance. Library defaults are European and generic literature compilations (FAO, FAOSTAT, IAEA 2010, Baes and Sharp 1984, Panagos et al. 2013, BAPPET, Trapp and co-authors). They are the wrong numbers wherever a later instrument supplies a site value and says the site value governs.
