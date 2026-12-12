# Lunar calibration working papers

Compiled by Amanda Hall, Hill-Richardson, 6 March 2026, for the Investment Committee paper due in the 2 April 2026 book. These are working notes. They are not the paper, and they are not an ESA deliverable.

## How to use these notes

The cost and comparison schedule is authoritative for any numeric value that also appears here. Where these notes round a figure, use the schedule.

The External record supersedes a status claim only where it says so. It does not replace the December 2023 consortium close-out as the source for what that note said.

Do not blend comparison sets. The close-out "1088" PROBA-V table, the 2024 journal tables, and the October 2025 comparison report are different processings. Bias reduction, the VNIR mean, and the usability flags are computed only from the schedule's close-out table.

The consortium figures were embedded images. They are not in this pack. Do not invent a lunar spectrum, a Langley plot, or a toolbox screenshot.

## Correction log

1. One draft sentence in the close-out types the portal body as "COES". The body is CEOS. The URL in the note is https://calvalportal.ceos.org/lime.
2. These notes round the close-out SWIR LIME 2 average to about -70.85 percent. The schedule carries the printed table value. The schedule governs.
3. The close-out prints combined uncertainty totals of 5.20, 5.05, and 5.20 percent for its three example cases. A fresh root-sum-square of the printed components does not match two of those totals at the hundredth. Recompute. Do not copy the printed totals into the reported combined-uncertainty column.
4. The close-out heads project management as Task 3 and, in the same section, says Task 5 covered project management. Do not renumber the consortium tasks.
5. A close-out footnote says the Cimel-band uncertainty "can be considered fix". Read "fix" as "fixed". Do not carry the typo into committee prose.
6. The abbreviation GLOD is listed with a blank expansion. No expansion was found in the close-out or in the external record. Do not invent one.
7. The close-out says the LIME 1 paper is under review as EGUsphere manuscript egusphere-2023-1539. That status is superseded by the External record.
8. The close-out says coefficients are updated annually. The External record does not confirm a fixed annual cycle.
9. The close-out says a portal collecting only name, affiliation, and email will be GDPR compliant. That sentence is the consortium's proposal, not a compliance finding.
10. The close-out signature block names Marc Bouvet on the ESA approval line and leaves the date blank. Version 0.1 is marked Draft. Do not describe the 20 December 2023 note as ESA-approved. Do not invent a job title for him.

## 1. Consortium close-out note

Source in hand: "Project final technical report and executive summary" for "Improving the Lunar Irradiance Model of ESA", version 0.1, 20 December 2023, status Draft, distribution described as not yet resolved between public and consortium-private. Organisation line on the note: NPL, VITO, UVa. Cover date on the note: 20 December 2023.

The note says it was produced as part of the ESA-funded project under ESA contract 4000136003/21/I-DT-lr. That sentence describes the consortium note. It does not describe a Hill-Richardson paper.

### 1.1 People named on the consortium note

Written by Agnieszka Bialek, NPL, 20 December 2023. Reviewed by the consortium, organisation NPL, name and date blank. Approved by ESA: Marc Bouvet, date blank.

Names in the abstract block, as printed: Agnieszka Bialek, Pieter De Vis, Jacob Fahy, Carlos Toledano, Javier Gatón, Ramiro González, Stefan Adriaensen, Africa Barreto.

Project meetings by teleconference included Marc Bouvet of ESA, NPL, the University of Valladolid (UVa), and VITO (Vlaamse Instelling voor Technologisch Onderzoek; Flemish Institute for Technological Research).

### 1.2 Purpose, as stated

Absolute calibration of Earth-observation sensors matters for long-term stability and interoperability of climate records. Sensors are characterised before flight. Launch and the space environment cause ground-to-orbit and in-orbit degradation, so in-flight calibration is required.

The Moon is a photometrically stable vicarious source, in the range of Earth radiometric levels, and free of atmospheric interference at the satellite. Using it requires a model of disk-integrated irradiance as Sun-Earth-Moon geometry changes. The longest cycle named is the Saros: 223 synodic months, which is 18 years, 11 days, and 8 hours. The shortest cycle named is phase angle, about 28 days between full moons.

The note's view of earlier models, principally ROLO (RObotic Lunar Observatory), is that they have been useful for monitoring radiometric stability, but observed absolute differences of 5 to 10 percent have kept the Moon from serving as an absolute radiometric reference. An uncertainty-quantified lunar irradiance model would let the community calibrate sensors on orbit without the constraints of terrestrial targets.

### 1.3 Predecessor and this contract

Predecessor project: "Lunar spectral irradiance measurement and modelling for absolute calibration of EO optical sensors", ESA contract 4000121576/17/NL/AF/hh. Partners named: National Physical Laboratory (United Kingdom), University of Valladolid (Spain), and VITO (Belgium). Measurements from Pico Teide and Izaña Observatory, Spain, over a period of more than two years. Aim: an improved model based on ROLO, compared with ROLO/GIRO and with satellite observations of the Moon.

At the close of that project the note says a Lunar Irradiance Model of ESA (LIME) had been built from ground-based multispectral observations at Teide Peak, based on the ROLO formulation, with an uncertainty analysis from instrument calibration through model regression, achieving 2 percent expanded uncertainty (k=2) at the measured spectral bands. Observations were continuing, to widen phase and libration coverage, with new versions expected each year. See the correction log before repeating the annual-update sentence as a current fact.

This contract, 4000136003/21/I-DT-lr, "Improving the Lunar Irradiance Model of ESA", is described as further developing LIME, acquiring hyperspectral lunar measurements, improving the spectral interpolation and the uncertainty analysis, and giving the lunar-calibration community a Git-hosted Python module and graphical interface called the LIME toolbox (LIME-TBX). The note says 450 Langley plots from the Cimel photometer had been collected and fitted for the model coefficients. Do not replace 450 with any count in the External record. Report both, in their own sentences.

### 1.4 Photometer and traceability

The instrument named for the irradiance measurements is the Cimel 318-TP9, a multispectral Sun photometer modified for the dynamic range of the Moon as well as the Sun, and therefore called a solar-lunar photometer. A multispectral instrument was chosen because the note says it had a better dynamic range than a hyperspectral instrument. The 318-TP9 also measures polarisation, which was used to observe the change in lunar polarisation with phase angle. The note says polarisation measurements of the Moon are scarce, and that the degree-of-linear-polarisation model from the previous project drew interest.

Extra-terrestrial lunar irradiance is retrieved with night-Langley plots. The Moon is observed for a couple of hours as it rises or sets, so the path through the atmosphere changes, and the observations are extrapolated to the irradiance with no atmosphere for that night. Nights over several years sample phase and libration. The note says the Cimel 318-TP9 calibration is traceable to the SI through the National Physical Laboratory primary radiometric scale. Uncertainty in the resulting model is estimated by Monte Carlo methods, with expanded uncertainty of about 2 percent (k=2) at the Cimel bands.

A footnote says the LIME uncertainty at the Cimel bands can be considered fixed, although Monte Carlo simulations in the LIME-1 project showed a small dependence of that uncertainty on phase angle. The footnote points to www.comet-toolkit.org.

### 1.5 Hyperspectral objective and instrument requirements

Stated objective of this project: demonstrate an estimated radiometric uncertainty below 2 percent (k=2) for lunar-disk irradiance simulations at any wavelength from 400 nm to 2500 nm, by using hyperspectral measurements to interpolate the LIME output at the Cimel bands.

The note does not say that objective was demonstrated at every wavelength. Do not close it.

Instrument requirements were set from synthetic data. The starting point was the uncertainty of the then-current LIME model at six Cimel bands. A simulated hyperspectral measurement was interpolated with NPL tools. The note describes red points as high-accuracy multispectral measurements and a green curve as hyperspectral data with relative uncertainty at the level of 5 percent (k=1). Three cases were run. For all three, the note says the combined uncertainty is at the level of a 5 percent threshold. That "at the level of" sentence is the consortium's description of its example cases. It is not a statement that a later candidate unit passed or failed a screen.

Requirements stated for the hyperspectral instrument:

| Characteristic | Value | Comment in the note |
| --- | --- | --- |
| Spectral range | 400 nm to 2500 nm | Statement of work |
| Field of view | 1 degree | Moon max subtends less than 0.6 degree |
| Spectral resolution | Around 10 nm | Matches then-current Cimel bandwidth |

Exemplary uncertainty components at 500 nm, as printed. Non-linearity is 1.00 percent in each case. The printed total is what the note shows. It is not the figure to report as a recomputed combined uncertainty.

| Component | Case 1 | Case 2 | Case 3 |
| --- | --- | --- | --- |
| Relative radiometric uncertainty | 0.95% | 3.00% | 0.95% |
| Noise | 0.02% | 3.00% | 0.50% |
| Non-linearity | 1.00% | 1.00% | 1.00% |
| Stray light | 5.00% | 2.50% | 5.00% |
| Temperature sensitivity | 0.10% | 0.50% | 0.10% |
| Printed total | 5.20% | 5.05% | 5.20% |

The note's practical conclusion: small uncertainties on the interpolated hyperspectral data need small random and systematic uncertainties on the Cimel data, and small random (with wavelength) uncertainties on the hyperspectral data. Noise will vary with phase angle and can become unusable even with long averaging.

The ASD FieldSpec Pro 4 was selected as a market spectroradiometer meeting the general requirements. Laboratory tests before field installation covered spectral response function, field of view and its homogeneity, and signal-to-noise. Details were left to deliverable D-1.

Field adaptation: 1 degree lens plus scrambler in a holder, with the fibre in a protective conduit; a waterproof enclosure with thermal stabilisation; LabVIEW software for automated acquisitions through the night.

### 1.6 Izaña campaign and wavelength masks

The Izaña field campaign started in April 2022, ran through the end of June 2022, and was extended for another month of measurements in September 2022. A later sentence in the same note calls the ASD work a 4-month campaign. Report the dated window, and you may note that the consortium also called it a four-month campaign. Do not drop either.

ASD data were propagated to top of atmosphere with Langley plots, then calibrated and converted to lunar reflectance using the TSIS-1 solar irradiance. Noisy wavelengths, including absorption features, were omitted and replaced by spectral interpolation. Masked intervals, as printed:

- 300 nm to 400 nm
- 680 nm to 690 nm
- 713 nm to 740 nm
- 757 nm to 769 nm
- 809 nm to 840 nm
- 890 nm to 1000 nm
- 1090 nm to 1181 nm
- 1307 nm to 1540 nm
- 1740 nm to 2080 nm
- 2345 nm to 2500 nm

Top-of-atmosphere ASD data were divided into bins of 10 degree phase angle spanning -95 degrees to 95 degrees. The mean spectrum in each bin was interpolated linearly onto a phase grid with steps of 1 degree. Those reflectances are the reference ASD dataset used in LIME-TBX.

A later sentence says that, after processing, the reference ASD dataset provides lunar reflectances between 400 and 2500 nm with 1 nm spectral sampling, and phase angles from -90 degrees to 90 degrees with 1 degree sampling. Report the bin span (-95 to 95) and the reference-grid span (-90 to 90) as separate facts. Do not collapse them.

Outputs after rescaling to Cimel bands are stored in DB-1.

### 1.7 Photometer upgrade

The Cimel lunar photometer had 9 filters ranging from 340 nm to 1640 nm. The two ultraviolet bands, 340 nm and 380 nm, were not suitable for lunar observations because the lunar signal was too low. They were replaced with 550 nm and 780 nm. The irradiance processing chain was updated so Langley retrievals could run in the new channels, in software SW-1.

A later sentence says the measurements that underpin the model cover 440 nm to 1640 nm in 12 narrow spectral bands, with ASD hyperspectral measurements supplying relative spectral shape between those bands. Report the 9-filter pre-upgrade description and the 12-band measurement description in their own sentences. Do not force them into one count.

The same later sentence says one limitation is the lack of reliable Cimel observations beyond 1640 nm, up to the 2500 nm upper limit of LIME. The proposed change is to modify another Cimel radiometer by adding a 2200 nm channel. That is a proposed follow-on measurement. It is not a commitment by Hill-Richardson to pay for it, and it is not an ESA commitment.

### 1.8 Spectral interpolation

LIME v01 was developed from SI-traceable observations at the Cimel bands, then extended from 400 nm to 2500 nm with a blended spectrum from Apollo lunar rock samples. This project replaced that shape, as the default, with the Izaña ASD observations. The Apollo spectrum remains an option inside LIME-TBX.

The method, implemented with the comet_maths module of the CoMet toolkit, scales the ASD data so that the spectrum passes through the Cimel points after the Cimel spectral response function is taken into account, and propagates uncertainty, including a term for the choice of interpolation method. Scaling factors at the Cimel wavelengths are interpolated and applied to the ASD measurements. LIME-TBX uses the ASD spectrum nearest in phase angle on the 1 degree grid. The same method can optionally be applied to the Apollo spectrum.

### 1.9 Uncertainty propagation

Monte Carlo propagation through the chain uses the CoMet toolkit (www.comet-toolkit.org). The note breaks the chain into steps: uncertainties on the top-of-atmosphere Langley-corrected lunar reflectance from the Cimel measurements; propagation through the LIME model fit; propagation inside LIME-TBX to the reflectance for a requested observation. ASD reflectance uncertainties are propagated from measurement through calibration and binning. ASD and LIME reflectances are then combined. A model uncertainty from the interpolation is included. The result is combined with a solar irradiance model to give hyperspectral lunar irradiance uncertainties.

The note spells "reflectances" as "refelctances" once. Use the correct spelling in committee prose.

### 1.10 Sensor comparisons in the close-out

Sensors named for comparison with the LIME toolbox implementation: Proba-V cycles of lunar acquisitions, Sentinel-3 lunar acquisitions, and Pléïades lunar acquisitions. The note also repeats comparisons with GIRO, which it defines as the GSICS implementation of the ROLO model.

The qualitative bounds in the note, which must be reported as the close-out's own summary and not replaced by later tables:

- GIRO: expected percentage differences 2 to 4 percent.
- Sentinel-3: below 3 percent for all bands apart from 401 nm.
- PROBA-V: -1.5 percent to 1.5 percent, apart from the SWIR band.
- Pléiades: LIME irradiance is lower than the Pléiades irradiance, which had been calibrated by other vicarious methods. Differences on the order of 3.5 to 6 percent, depending on band. For those simulations the satellite operator's phase angle, libration angles, and distance correction were used directly, so the step from position to angles was omitted.

The note says the updated coefficients agree better in absolute level with PROBA-V for all VNIR bands, and that short-term temporal variation is significantly reduced. Do not repeat "all VNIR bands" as Hill-Richardson's conclusion unless the recomputed absolute biases support it band by band. The close-out table is the "1088 lunar model" comparison. Keep that label. The schedule holds the printed averages and standard deviations. These notes' rounded SWIR figure is not the value to print.

Issues the note itself flags:

- A possible lunar phase dependency for all bands at low phase angles, below 10 degrees.
- PROBA-V SWIR data processing is to be re-assessed. The results do not agree with other absolute calibration methods.

### 1.11 Night-time aerosol optical depth

Task 1.6 compared night-time aerosol retrieval using LIME version v01 with the ROLO implementation for Moon photometry (RIMO) and with the RIMO correction factor (RCF). The note says LIME is a substantial improvement over ROLO/RIMO for night-time AOD. Departures from the RCF reference are described as consistent with the 2 percent uncertainty expected for LIME. Standard errors below 0.014 were found in the linear fit of AOD RCF against AOD LIME, except for Cimel bands on the InGaAs detector (1020i and 1640 nm).

Quantified standard errors are in the schedule. These notes do not repeat them, so that the schedule remains the only copy. Bands described only as below 0.014 do not have a point value. Do not invent one.

The note says the 1640 nm RCF-versus-LIME standard error is higher than the RCF-versus-RIMO standard error, and that the RCF-LIME standard error at silicon 1020 nm and at InGaAs 1020 nm differs by about an order of magnitude. Problems that remain: low phase angles, where more measurements near full moon are still needed; the InGaAs bands; and a zenith-angle dependence of night-time AOD retrieved with LIME.

RCF was built to produce accurate AOD, not SI-traceable extraterrestrial lunar irradiance. LIME's measurements are SI-traceable. RCF cannot be used to infer lunar irradiance. AOD retrieval with LIME is described as a check on model uncertainty, not as a substitute for the irradiance calibration.

### 1.12 Toolbox

Task 2 was to build LIME-TBX so a user can run LIME and compare it with remote-sensing measurements, especially ESA sensors. Requirements were in Annex 1 of the statement of work and were agreed with ESA in deliverable D-6. The stated function is to simulate a lunar observation for any observer position, or for a satellite sensor with a specified spectral response function, at any date and time.

The toolbox uses the hyperspectral ASD reflectance as the default interpolation spectrum and the Apollo rock spectrum as an option. It provides uncertainty estimates, a desktop interface and a command line, visualisation, and import and export. Predefined and custom instrument spectral response functions can be used. Comparison against a satellite or against in situ measurements is a separate function.

### 1.13 Deliverable register, as named in the note

These are consortium deliverables of the ESA contract. They are not Hill-Richardson deliverables.

| Identifier | Name in the note |
| --- | --- |
| D-1 | Lunar hyperspectral measurements: instrument requirement specification and observational strategy for LIME |
| DB-1 v1 | Database of hyperspectral lunar irradiance and reflectance measurements performed in this project |
| DB-1 v2 | Same database, plus measurements available from external sources |
| HW-1 | Upgraded lunar photometer |
| SW-1 | Updated lunar irradiance processing chain |
| D-3 | Updated LIME algorithm theoretical basis document |
| SW-2 v2 | Updated LIME model software |
| SW-3 | LIME-TBX |
| DB-2 | Database of remote-sensing lunar observations in GLOD format |
| D-4 | Updated LIME comparison to various datasets |
| D-5 | Report on the impact of using the LIME model on the stability and accuracy of aerosol retrieval, day versus night |
| D-6 | LIME-TBX requirement document |
| D-7 | LIME-TBX technical specification |
| D-8 | LIME-TBX verification plan |
| D-9 | LIME-TBX verification report |
| D-10 | LIME-TBX user manual |

### 1.14 Outreach, publications, and data, as printed in December 2023

The note says LIME 1 outcomes were summarised in a peer-review manuscript then under review: Carlos Toledano et al., LIME: Lunar Irradiance Model of ESA, a new tool for the absolute radiometric calibration using the Moon, MS No. egusphere-2023-1539. Superseded status is in the External record. Keep the manuscript number as the predecessor identifier.

Meetings, printed as follows. If this list is quoted, quote it as printed, including "Join":

- ESA LPS 2022
- BIPM WMO, September 2022. The note prints this as "BIPMWMO, September 2022".
- GSICS 2023 Annual Meeting, March 2023
- 4th Join GSICS/IVOS Lunar Calibration Workshop, Dec 2023

The note says Tom Stone, at that December 2023 workshop, commented more than once that LIME has a robust uncertainty evaluation within the GSICS community. Attribute that remark to the close-out's report of the workshop. Do not upgrade it to a GSICS endorsement.

LIME 1 deliverables and model coefficients: the note points users to the CEOS Cal/Val portal, https://calvalportal.ceos.org/lime. The sentence that says "COES" is the typo in the correction log.

Zenodo datasets, as printed:

- De Vis, P., Gatón Herguedas, J., Toledano, C., González, R., MacLellan, C., and Ramsay, R. (2024). LIME ASD spectral lunar reflectance dataset (1.0.2). https://doi.org/10.5281/zenodo.10540556
- Toledano, C., González, R., Adriaensen, S., Gatón Herguedas, J., and De Vis, P. (2024). LIME Cimel spectral lunar irradiance dataset (1.0.0). https://doi.org/10.5281/zenodo.10534334

### 1.15 Legacy and the proposed continuation

The note says coefficients are on the CEOS Cal/Val portal and are updated annually as in situ measurements increase. See the correction log. It says 450 Langley plots were used to fit the model.

Future work is described as a CCN to the current project, aimed at further improvement of LIME and at dissemination and maintenance of LIME-TBX. A dedicated website is proposed: publications, documentation, toolbox access, and a forum, with questions answered within a working week. The note says the site would include a general presentation, access to code, and installers for Linux, Windows, and Mac, restricted to registered users. Personal data proposed for collection: name, affiliation, and email only. A quarterly report on registration, use, and access is proposed. See the External record before calling that design GDPR-compliant.

Software maintenance: problem reports tracked in the git repository; documentation kept in line with the software; the requirement document updated from ESA requests and from GSICS lunar-calibration feedback.

Further interpolation work proposed in the CCN: better ASD fore-optics, with a larger and better understood field of view, less sensitive to small pointing offsets and to the changing shape of the Moon; additional automated quality checks and outlier removal on the Langley plots, with uncertainty propagation.

The model has two parts: disk-integrated lunar irradiance, and degree of linear polarisation (DoLP), the latter depending on phase angle only. Proposed improvements: extend DoLP with hyperspectral data; improve interpolation between Cimel wavelengths; improve filtering of Cimel data; model the angle of linear polarisation (AoLP).

### 1.16 Abbreviations, as printed

Preserve these expansions, including British spelling and the singular "Satellite". Insert the missing space in the USGS expansion when the table is set in the committee paper. Leave GLOD blank.

| Abbreviation | Stands for, as printed | Notes, as printed |
| --- | --- | --- |
| AOD | Aerosol Optical Depth | |
| AoLP | Angle of Linear Polarisation | |
| ASD | Analytical Spectral Devices | Instrument manufacturer |
| ATBD | Algorithm Theoretical Basis Document | |
| CEOS | Committee on Earth Observation Satellite | |
| DB | Database | |
| DoLP | Degree of linear polarisation | |
| ESA | European Space Agency | Project customer |
| GIRO | GSICS implementation of the ROLO model | |
| GSICS | Global Space-based Inter-Calibration System | |
| GLOD | | |
| LIME | Lunar Irradiance Model of ESA | |
| NPL | National Physical Laboratory | Project partner |
| RCF | RIMO Correction Factor | |
| RIMO | ROLO implementation for Moon photometry observation | |
| ROLO | Robotic Lunar Observatory | |
| SW | Software | |
| SWIR | Short-Wave InfraRed | |
| USGS | United StatesGeological Survey | |
| TBX | Toolbox | |
| UVa | University of Valladolid | Project partner |
| VITO | Vlaamse Instelling voor Technologisch Onderzoek; Flemish Institute for Technological Research | Project partner |
| VNIR | Visual and Near InfraRed | |

Add Hill-Richardson abbreviations the paper actually uses. Do not add a guessed GLOD expansion.

### 1.17 References printed in the close-out

- [RD 0] ESA-EOPG-EOPGMQ-SOW-24. Improving the Lunar Irradiance Model of ESA.
- [RD 1] H.H. Kieffer and T.C. Stone. The Spectral Irradiance of the Moon. 2005. The American Astronomical Society. DOI: 10.1086/430185.

The note's reference list is short. The External record supplies the bibliographic details a 2026 paper needs. Do not drop [RD 1].

## 2. External record

Checked by Amanda Hall against public sources on 6 March 2026. Facts below are for citation. They are not a license to overwrite the close-out table in the schedule.

### 2.1 Publication status — supersedes "under review"

The manuscript egusphere-2023-1539 was the EGUsphere preprint, DOI 10.5194/egusphere-2023-1539, discussion opened 31 July 2023. It was published, not in Atmospheric Measurement Techniques, as:

Toledano, C., Taylor, S., Barreto, Á., Adriaensen, S., Berjón, A., Bialek, A., González, R., Woolliams, E., and Bouvet, M. (2024). LIME: Lunar Irradiance Model of ESA, a new tool for absolute radiometric calibration using the Moon. Atmospheric Chemistry and Physics, 24, 3649–3671. DOI: 10.5194/acp-24-3649-2024. Published 25 March 2024. Received 11 July 2023, revised 4 January 2024, accepted 20 January 2024.

The final title does not include the word "the" before "absolute", which the preprint title had.

A corrigendum dated 5 June 2024, DOI 10.5194/acp-24-3649-2024-corrigendum, adds ACTRIS IMP, grant 871115, to the financial-support statement. It does not revise the technical results. Cite the paper, and say the corrigendum does not change those results.

Pieter De Vis is a creator of both Zenodo datasets and is named on the consortium note. He is not an author of the 2024 Atmospheric Chemistry and Physics article. Do not add him to that author list. Sarah Taylor, NPL, is an author of the article and is the named writer of the predecessor executive summary. Emma Woolliams, NPL, is an author of the article and was the reviewer of that predecessor summary. Marc Bouvet is an author of the article and the ESA approver named on project signature blocks. The public signature tables do not establish a job title such as "technical officer". Do not invent one.

The article's abstract says approximately 590 lunar observations were acquired between March 2018 and December 2022, and describes approximately 590 nights suitable for Langley plots. That is not 590 detector readings, and it is not the close-out's 450 Langley plots. A separate master instrument supplied more than 1100 acquisitions over nine years. Do not use 1100 as the LIME fitted-set count.

The article's abstract states an expanded (k=2) radiometric uncertainty of about 2 percent at the lunar radiometer wavelengths. The detailed analysis says that at 95.5 percent coverage (k=2) all bands are well below 2 percent except 440 nm. Do not write that every wavelength, or every band, is below 2 percent.

Section 6.5 states spectral applicability of 400 nm to 2500 nm, at lunar phase angles between 2 and 90 degrees. That is not the same claim as a directly calibrated, uniformly 2 percent uncertainty at every wavelength.

### 2.2 Contracts and portals

Both contract numbers are public. 4000136003/21/I-DT-lr is the "Improving the lunar irradiance model of ESA" project. A public description of databases DB-1 and DB-2 names Stefan Adriaensen, VITO, as author (24 November 2023) and Marc Bouvet, ESA, as approver (26 January 2024). That approval is of the database description, not of the 20 December 2023 close-out note.

4000121576/17/NL/AF/hh is the predecessor. The public executive summary is titled "Lunar spectral irradiance measurement and modelling for absolute calibration of EO optical sensors". Sarah Taylor, NPL, writer; Emma Woolliams, NPL, reviewer; Marc Bouvet, ESA, approver, approval date 17 December 2019.

The CEOS Cal/Val portal page https://calvalportal.ceos.org/lime was still the LIME landing page when these notes were checked. It describes the project as led by the National Physical Laboratory, collaborating with the University of Valladolid and the Flemish Institute for Technological Research (VITO). It has not been withdrawn. The active project and download site is https://lime.uva.es/ , including https://lime.uva.es/downloads/ . Describe the university site as the active download location, not as a replacement that retires the CEOS URL.

LIME-TBX, as described on the project site, simulates lunar irradiance, reflectance, and polarisation; accepts geographic, selenographic, or satellite geometry; integrates a user spectral response function; and compares simulations with observation files. Monte Carlo uncertainty propagation uses CoMet. The article distinguishes ESA-owned coefficient-retrieval code from the toolbox that reproduces model outputs. A statement in the article that toolbox code would be shared in autumn 2024 was a plan, not evidence that the share had occurred.

Coefficient versions are selectable and have been updated during 2024 and more than once in 2025. That record does not establish an annual release cycle. In the paper, say the December 2023 note stated an annual practice, and that the later public record shows selectable versions rather than a confirmed annual cycle. Identify that the committee is not tying its recommendation to one unnamed coefficient file.

### 2.3 Zenodo identifiers — do not collapse them

- ASD dataset: title "LIME ASD spectral lunar reflectance dataset", version 1.0.2, published 25 January 2024, DOI 10.5281/zenodo.10540556. Creators, in record order: Pieter De Vis; Javier Gatón Herguedas; Carlos Toledano; Ramiro González; Christopher MacLellan; Robbie Ramsay.
- Cimel dataset: title "LIME Cimel spectral lunar irradiance dataset", version 1.0.0, published 19 January 2024, DOI 10.5281/zenodo.10534334. Creators: Carlos Toledano; Ramiro González; Stefan Adriaensen; Javier Gatón Herguedas; Pieter De Vis.
- The 2024 article's data-availability statement links the Cimel dataset as 10.5281/zenodo.10534333. That is a different identifier from 10.5281/zenodo.10534334. Cite both, and say they are not the same token. Do not silently replace one with the other.

The ASD record warns of additional systematic absolute-calibration uncertainties greater than 5 percent, beyond the uncertainties stored in the files. LIME-TBX scales those spectra through the better-calibrated LIME reflectances at the Cimel wavelengths. Say that. Do not present the ASD spectra as an independent 2 percent absolute scale.

### 2.4 ROLO, GIRO, and the December 2023 workshop

Kieffer, H. H., and Stone, T. C. (2005). The Spectral Irradiance of the Moon. The Astronomical Journal, 129(6), 2887–2901. DOI: 10.1086/430185. The abstract reports 32 wavelengths from 350 nm to 2450 nm, more than 1000 observations at each wavelength, an average fit residual below 1 percent, and the ability to track sensor-response changes at the 0.1 percent level. The fit residual and the 0.1 percent tracking figure are not absolute radiometric accuracy.

USGS states that ROLO relative precision is approximately 1 percent, and that the absolute scale of the ROLO data and lunar model has an uncertainty estimated at approximately 5 to 10 percent, based on comparisons of spacecraft instrument calibrations. That is not a universal signed ROLO-versus-satellite bias. The close-out's "observed absolute differences of 5 to 10 percent" is the consortium's sentence. Report it as such, and report the USGS formulation beside it. Do not treat them as one rewritten claim.

The article says LIME predicts 3 to 5 percent higher lunar-disk-integrated irradiance than ROLO/GIRO in the visible and near infrared, with smaller differences at longer wavelengths. That is a model-to-model statement. It is not the close-out's "2 to 4 percent" GIRO bound, and it is not Table E1 below.

GIRO means GSICS Implementation of the ROLO model. It is a common implementation of ROLO, not an independently measured replacement reflectance model.

The documented name of the December 2023 meeting is the Fourth Joint GSICS/IVOS Lunar Calibration Workshop, 4–8 December 2023, EUMETSAT Headquarters, Darmstadt, hosted with USGS. In Hill-Richardson's own sentences, use "Joint". If the close-out outreach list is quoted, keep the printed "Join" inside the quotation only.

### 2.5 Instrument facts from the article and the datasets

The article identifies a CE318-TP9. The ESA instrument, serial 1088, began operation in March 2018. The close-out caption "1088 lunar model" may be glossed as that instrument serial. Do not redefine 1088 as an observation count.

Nine standard filter centers stated for that photometer: 340, 380, 440, 500, 675, 870, 937, 1020, and 1640 nm. Do not mistake that list for the subset used to fit the lunar model, and do not drop the close-out's statement that 340 nm and 380 nm were replaced with 550 nm and 780 nm for lunar work. Both sentences stay.

Teide Peak Observatory, 3555 m above sea level, is identified as the main measurement site. Izaña Observatory, 2401 m, is the backup when Teide Peak is not operating. The article reports 60 percent of operating days at Izaña and 40 percent at Teide Peak. These are ground-based extrapolations, not measurements made above the atmosphere.

TSIS-1 is the solar spectrum used to convert extraterrestrial lunar irradiance to reflectance. Citation: Coddington et al. (2021), The TSIS-1 Hybrid Solar Reference Spectrum, Geophysical Research Letters, 48, e2020GL091709, DOI: 10.1029/2020GL091709.

CoMet is the Community Metrology Toolkit, for handling and propagating measurement uncertainty, including correlations. Components named publicly include punpy, obsarray, and comet_maths. It is not a lunar model.

The article describes the photometer calibration as traceable to NPL's primary cryogenic radiometer, transferred through calibrated detector and lamp standards to the spectral-channel responsivities. That, with the Langley extrapolation, is what puts the irradiances on an SI-traceable scale.

### 2.6 Three published comparison sets — do not blend

None of these replaces the schedule. None of them is an input to the bias-reduction arithmetic.

Table E1. Atmospheric Chemistry and Physics, 2024, Tables 10 and 11, mean difference and standard deviation, in percent, as published. The paper describes LIME irradiances as slightly lower than Pléiades irradiances. Do not reverse the signs. The paper says PROBA-V SWIR lunar-pixel masking and processing are immature and need investigation. The 25.2 percent SWIR figure must not be presented as demonstrated LIME model error. For Sentinel-3B, the paper says calculated instrument irradiances were within the 2 percent uncertainty range for most bands. Do not assign that sentence to every Sentinel-3 channel or to both Sentinel-3 spacecraft. The close-out's separate "below 3 percent except 401 nm" sentence still has to be reported as the close-out's sentence.

| Sensor | Band | Mean difference (%) | Standard deviation (%) |
| --- | --- | --- | --- |
| PROBA-V | Blue | -0.7 | 0.9 |
| PROBA-V | Red | -0.0 | 0.6 |
| PROBA-V | NIR | 1.2 | 0.7 |
| PROBA-V | SWIR | 25.2 | 0.4 |
| Pléiades-1B | Blue | 3.2 | 1.4 |
| Pléiades-1B | Green | 4.7 | 1.1 |
| Pléiades-1B | Red | 4.5 | 0.9 |
| Pléiades-1B | NIR | 6.8 | 1.1 |
| Pléiades-1B | PAN | 6.1 | 9.6 |

Table E2. Same paper, Table 12, LIME versus GIRO for the PROBA-V spectral responses. LIME is higher by these amounts. This is not an instrument-minus-model table.

| Wavelength | 450 nm | 645 nm | 834 nm | 1665 nm |
| --- | --- | --- | --- | --- |
| LIME higher than GIRO | 4.4% | 3.4% | 3.2% | 3.0% |

Table E3. Public comparison report, version 1.8, 23 October 2025, Table 3, PROBA-V means after outlier removal. A different processing and model state. Not a correction to Table E1, and not a substitute for the 1088 schedule.

| Band | Blue | Red | NIR | SWIR |
| --- | --- | --- | --- | --- |
| Mean difference (%) | -2.880 | -0.011 | -0.003 | -73.395 |

The extreme SWIR results in the close-out table, in Table E1, and in Table E3 are a reason to keep the processing caveat, not a reason to average the SWIR cells.

### 2.7 Other lunar-calibration programmes, as known on 6 March 2026

air-LUSI. NIST's 20 May 2025 release says the March 2025 airborne lunar data were 10 times more accurate than previously available data, with SI-linked data and uncertainty released. NASA reported on 2 March 2026 that a further three-week ER-2 campaign had finished on 5 February 2026, observing from about 70,000 feet, above 95 percent of the atmosphere. Do not assign a new numerical uncertainty to that February campaign. NASA's instrument description distinguishes demonstrated performance below 0.8 percent (k=1) from 400 nm to 950 nm from an expected future performance below 0.5 percent (k=1). Do not compare those k=1 figures with LIME's k=2 figure as if the coverage factor were the same.

ARCSTONE. Launched 23 June 2025. NASA reported on 28 January 2026 that the six-month primary technology demonstration was complete, extended operations had begun, and more than 240 lunar observations had been taken. Processing and validation were still underway. The accuracy goal below 0.5 percent (k=1), and the design range 350 nm to 2300 nm, are goals, not a validated end-product uncertainty.

CLARREO Pathfinder, pre-launch material only. Planned lunar observations to improve the lunar-reflectance reference and to update ROLO, with an expected improvement described as about a tenfold uncertainty reduction. That is an objective. A 2024 presentation gives 350 nm to 2300 nm and a reflectance-uncertainty objective of at most 0.3 percent (1 sigma). Do not report it as achieved.

USGS continuation. Absolute-uncertainty goals of 1 percent in VNIR and 2 percent in SWIR are programme goals, alongside NIST SI-traceability work. They are not a statement that the legacy ROLO absolute-scale uncertainty has already been reduced to those values.

### 2.8 Later than this paper — do not include

The following were noted only so they are not written into a paper dated March 2026.

- NASA reported that CLARREO Pathfinder launched on 15 May 2026 and was installed on the International Space Station on 22 May 2026. The announcement is dated 26 May 2026. Out of scope for the 2 April 2026 book. Do not report a launch or an installation.
- An October 2026 GSICS presentation on LSICS, with Thomas Stone named as coordinator and a version 1 aimed at the fourth quarter of 2026, is later than this paper. Do not include LSICS.

### 2.9 GDPR

Regulation (EU) 2016/679, Article 5(1)(c), requires personal data to be adequate, relevant, and limited to what is necessary for the purposes for which they are processed (data minimisation). Collecting only name, affiliation, and email does not, by itself, establish compliance. Article 5(2) requires the controller to be able to demonstrate compliance. Lawful basis, transparency, retention, and security are separate duties. The paper may say the consortium proposed those three fields. It must not say the proposal is therefore GDPR-compliant.

## 3. Hill-Richardson candidate unit

ASD FieldSpec 4, bench identity HR-17, serial HR17-4418, measured at the Jenniferfurt laboratory in February 2026. This is not a consortium instrument and it was not in Izaña. Component percentages are only in the schedule, sheet Uncertainty, case HR-17. There is no printed total. Do not describe Cases 1 to 3 as failed field instruments. They were synthetic requirement cases in the close-out.

The affordability build is also only in the schedule. Planning allowances for NPL, VITO, and UVa support are Hill-Richardson planning figures for an 18-month teaming proposal. They are not historical prices of contracts 4000136003/21/I-DT-lr or 4000121576/17/NL/AF/hh.
