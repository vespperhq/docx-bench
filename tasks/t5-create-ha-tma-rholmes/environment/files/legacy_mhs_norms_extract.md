# Steward extract — MHS Normative Data, Version 2.00.02

Prepared by Data Products staff, Ferrell-Wilson, 4 March 2026, for the Quality and Data Governance Committee.

This is a working extract of the Defense Health Agency catalog copy of *MHS Normative Data for the MHS Data Repository*, Version 2.00.02, dated 1 August 2012, still carried as the MDR current normative specification. It is not a new specification. Blanks in the 2012 text are marked `[blank in source]`. Wording that disagrees with itself is left in disagreement. Open questions at the end are not decisions.

The 2012 cover reads, in order: 01 August 2012; MHS Normative Data; for the; MHS Data Repository (); (Version 2.00.02); Current Specification. The parentheses after MHS Data Repository are empty in the source.

Company metadata on the 2012 file still says HA / TMA. Originators named in the revision history are M. Weston and R. DeSagun. Those names are historical. They are not the originator of any 2026 revision.

## Revision history as printed in Version 2.00.02

There are two separate rows dated 02/21/2012, both numbered 2.00.01. Both are printed below. They were not duplicates to be collapsed.

| Version | Date | Originator | Para/Tbl/Fig | Description of Change |
| --- | --- | --- | --- | --- |
| 1.00.00 | 10/30/2009 | M. Weston | Appendix D Appendix F Appendix G | Clarification of “total” RVU Scope, Active Duty Married flag, Gender Addition of Appendix G. Peer Groups |
| 1.01.00 | 09/03/2010 | M. Weston | Page 16 Pages 18-19 | DMISID Norms: change to RWPs based on MS-DRG and Total RVUs based on Enhanced Total RVU Enrollment Norms: change from Simple RVUs to Total RVUs |
| 2.00.00 | 09/30/2011 | M. Weston | Appendix A Appendix C Appendix D Appendix E | Added Regression Coefficients and other permanent reference tables for MS DRGs; and added DRG to previous names for clarification- Appendix A. Removed redundancy and re-numbered Appendices. Changed SADR to CAPER according to FY and updated other input resources. Changed APG to either Enhanced Total RVU or deleted. Added COMBEN and MARITAL_STATUS to enrollment normative data- Appendix D. |
| 2.00.01 | 02/21/2012 | R. DeSagun | Temporary SIDR NORMS Processing Fields for MS-DRGs | Removed variable PEERGRP Corrected Derivation column for COMBEN and MAR_COMBEN to remove the word ‘Binary’ as they are not binary fields Corrected Derivation column for XFRO else statement |
| 2.00.01 | 02/21/2012 | R. DeSagun | Permanent SIDR Norms Fields for MS-DRGs | Removed MS_ prefix on all variable names |
| 2.00.02 | 08/01/2012 | R. DeSagun | Page 6 | SIDR Norms Data Manipulation: Capping limit on Permanent SIDR Norms fields |

## General section — carried text

Section title in the source: MHS Norms in the MDR Functional Specification.

Sub-header labels used in the general section, in order: Source; Input Feed; Organization and batching; Filters; Data Manipulation; Updating the Master Tables; Record layout and content; Special outputs; Appendices.

**Source.** The sources of data for the MHS Norms may include, but are not limited to, the following files:  DEERS, DMISID, TED-I, TED-NI, MEQS, PDTS, SADR/CAPER, SIDR, WWR, the Solucient Sourcebook, annual MGMA Cost Surveys and other sources as directed by TMA.

Sources of data for specific norms or groups of norms are described in the appendices.

**Input feed.** Input feeds for MHS normative data will be as specified in the file specifications for the relevant data sources. Source file format: SAS data set for internal MDR files, flat files for external sources. Private sector data will be updated no less frequently than every 2 years. MHS data will be updated annually. Normative data will be aggregated by fiscal year.

**Organization and batching.** Data will be sliced by FY. Normative data will be calculated and processed annually. The initial data will include annual normative estimates for each fiscal year from FY03 to present, when feasible.  Execution year norms will be estimated from historical norms, and inflated using approved inflation factors as appropriate.

Specific reprocessing requirements are outlined in the appendices. Filters, data manipulation, master-table updates, record layout, and special outputs are as specified in the appendices, except for the rules stated in those appendices below.

**Appendices as named in the 2012 general section:**

- Appendix A: Inpatient Record Norms
- Appendix B: MEPRS Record Norms
- Appendix C: DMISID Record Norms
- Appendix D: TRICARE Enrollment Record Norms
- Appendix E: Peer Groups

The body headings are slightly longer than that list: Appendix A is also titled Norms for the Standard Inpatient Data Record (SIDR); Appendix B, Norms for the MEPRS Table; Appendix C, Norms for the DMISID Table; Appendix D, Norms for the TRICARE Enrollment File (TEF); Appendix E, Peer Groups.

## Appendix A — SIDR norms, carried rules

Sources named in the appendix: Standard Inpatient Data Record (SIDR); DMISID Table; SIDR Norms Reference Table; National Hospital Discharge Survey.

Source file format: SAS data set. Scope of the records: FY2003 to present.

Time slicing:  Records are to be analyzed by FY to create normative estimates of death, variable cost, full cost, and length of stay measures.

Norms will be estimated on an annual basis and a table of norms coefficients will be created for use in retrofitting existing SIDRs and processing incoming SIDRs. These estimates will be used to assign normative data fields to each SIDR at the time of the feed.

When the lag time from the previous FY has resulted in reasonable data completion, and the MEPRS costs from that FY have been allocated to the SIDR records, the norms will be calculated and applied to the existing SIDRs during the annual retrofit. The norms reference tables for the most recently completed fiscal year will be adjusted for inflation to estimate norms for current and future fiscal year SIDRs. This process will be repeated every year.

Only SIDRs submitted from fixed inpatient military medical treatment facilities will be used to calculate military norms, and only those records will have normative values applied to them. Furthermore, SIDRs with outlying values for bed days, variable costs, and full costs will be trimmed from the data when these outliers result in unreasonable coefficients and estimates.

SAS will be used to perform data manipulations and norm estimates. The SIDR norms file for each FY must be saved for merges with subsequent SIDR feeds.

Two types of merges are required for this process, one to merge the most current SIDR norms file with regular SIDR feeds, and retrofits to update the normative values in those SIDR records when the workload and costs associated with SIDRs for a given FY are considered sufficiently complete to warrant an update of the norms.

In the event that any of the calculated Permanent SIDR NORMs fields goes over their respective format limit, ‘9’s will be filled into the field instead.

Record-level estimates from the SIDR norms file for each FY will be merged into the SIDR file for that FY.

In situations where there are new DRGs for a given FY that were not observed or recorded during the previous FY, normative values can be created by first grouping the previous FY’s SIDRs using the following year’s grouper to identify records that would have been grouped under the new DRG, and then estimating the normative values for the new DRGs. In cases where a new DRG appears to match closely with an old DRG, the old DRG norms may be used to approximate the new DRG norms until sufficient data on the new DRG is available.

Three types of fields are used during creation of SIDR-based norms. Temporary fields based upon permanent SIDR fields are used to apply the regression coefficients. The regression coefficients are stored as permanent fields in the SIDR Norms Reference Tables. Permanent fields are added to the SIDR records and populated with normative values for bed days, deaths, full costs, and variable costs.

DRG logic will apply to data FY04-FY09. MS-DRG logic will apply to data FY10+. With implementation of MS-DRG logic, the peer group coefficients were placed in a separate reference table.

With implementation of MS-DRG logic, the peer group coefficients were placed in a separate reference table. They were not folded back into the MTF coefficient table.

SIDR Norms Reference Tables will be placed in the [blank in source] for each FY, containing the logistic and log linear regression coefficients for predicting all SIDR-based norms by DRG and FY. These tables will be used to create norms in individual records in subsequent data feeds into the SIDR, as well as retrofits of the SIDR table.

SIDR Norms Reference Table for FY03 is based upon previous functional specification and censored linear regression models, and should not be used with processing logic for SIDRs from FY04 and later years. FY10 and later years are based on MSDRGs instead of DRGs.

The 2012 file also contains a full CMS-DRG (not MS-DRG) temporary-field list and a long CMS-DRG coefficient dictionary, including rows whose SAS name cell is blank. I did not retype that retired block into this extract. It remains in the archived Version 2.00.02 library. Names in that retired family include DACT, DAGE, LACT, FCACT, VCACT, PDACT, and PLACT, plus at least one death-model row with an empty SAS name whose derivation refers to a married-person term. The committee should decide whether any of that block is inlined in a 2026 specification. My recommendation, which is not a decision, is to leave it archived.

### Temporary SIDR norms processing fields for MS-DRGs

Copied from Version 2.00.02. The gender row does not state which sex is coded 1.

| SAS Name | Source Table | Source Variable | Derivation |
| --- | --- | --- | --- |
| COMBEN | SIDR | COMBEN | Variable identifying Beneficiary Group. (Comben *1) |
| RECAGE | SIDR | REC | Continuous variable describing age in years (recage *1) |
| DEATH | SIDR | DISPSTAT | Binary variable identifying inpatient stays ending in death(if recdisp=’20’ then death=1; else death=0;) |
| GENDER | SIDR | RECSEX | Binary variable identifying gender (recsex *1 ) |
| INF | SIDR | AGE | Binary variable identifying infants (if recage < 1 then inf=1; else inf=0;) |
| MAR | SIDR | MARITAL | Binary variable identifying married persons (if MARITAL=’M’, then MAR=1; else MAR=0) |
| XFRN | SIDR | ADMSRC | Binary variable identifying transfers in(if admsrc in (‘4’,’5’,’6’,’7’,’8’) then xfrn=1; else xfrn=0;) |
| XFRO | SIDR | RECDISP | Binary variable identifying transfers out (if recdisp in (‘02’,’05’) then xfro=1; else xfro=0;) |
| MAR_COMBEN | Derived | MAR*COMBEN | Variable identifying the interaction between Marital and COMBEN. (MAR*(COMBEN*1)) |

### Permanent regression coefficient reference table fields for MS-DRGs (MTF norms and civilian norms)

Copied from Version 2.00.02, including the derivation on `ms_lmarcomben`. I did not correct it.

| SAS Name | Format | Derivation |
| --- | --- | --- |
| msdrg | Char 3 | MEDICARE SEVERITY DIAGNOSIS RELATED GROUP (MS-DRG) |
| ms_cdage | BEST12 | Coefficient for variable AGE from NHDS logistic regression model on DEATH |
| ms_cddays | BEST12 | Coefficient for variable Beddays from NHDS logistic regression model on DEATH |
| ms_cdgender | BEST12 | Coefficient for variable Gender from NHDS logistic regression model on DEATH |
| ms_cdinf | BEST12 | Coefficient for variable Infant from NHDS logistic regression model on DEATH |
| ms_cdinter | BEST12 | Intercept term from NHDS logistic regression model on DEATH |
| ms_cdmar | BEST12 | Coefficient for variable Marital from NHDS logistic regression model on DEATH |
| ms_clage | BEST12 | Coefficient for variable Age from NHDS log linear regression model on BEDDAYS |
| ms_cldeath | BEST12 | Coefficient for variable Death from NHDS log linear regression model on BEDDAYS |
| ms_clgender | BEST12 | Coefficient for variable Gender from NHDS log linear regression model on BEDDAYS |
| ms_clinf | BEST12 | Coefficient for variable Infants from NHDS log linear regression model on BEDDAYS |
| ms_clinter | BEST12 | Intercept term from NHDS log linear regression model on BEDDAYS |
| ms_clmar | BEST12 | Coefficient for variable Marital from NHDS log linear regression model on BEDDAYS |
| ms_clxfrn | BEST12 | Coefficient for XFRN (transfer in) variable from NHDS log linear regression model on BEDDAYS |
| ms_clxfro | BEST12 | Coefficient for XFRO (transfer out) variable from NHDS log linear regression model on BEDDAYS |
| ms_dage | BEST12 | Coefficient for variable AGE from SIDR logistic regression model on DEATH |
| ms_dcomben | BEST12 | Coefficient for variable Comben from SIDR logistic regression model on DEATH |
| ms_ddays | BEST12 | Coefficient for variable Bed days from SIDR logistic regression model on DEATH |
| ms_dgender | BEST12 | Coefficient for variable Gender from SIDR logistic regression model on DEATH |
| ms_dinf | BEST12 | Coefficient for variable Infant from SIDR logistic regression model on DEATH |
| ms_dinter | BEST12 | Intercept term from SIDR logistic regression model on DEATH |
| ms_dmar | BEST12 | Coefficient for variable Marital from SIDR logistic regression model on DEATH |
| ms_fcage | BEST12 | Coefficient for variable Age from SIDR log linear regression model on FULLCOST |
| ms_fccomben | BEST12 | Coefficient for variable Comben from SIDR log linear regression model on FULLCOST |
| ms_fcdays | BEST12 | Coefficient for variable Bed days from SIDR log linear regression model on FULLCOST |
| ms_fcdeath | BEST12 | Coefficient for variable Death from SIDR log linear regression model on FULLCOST |
| ms_fcgender | BEST12 | Coefficient for variable Gender from SIDR log linear regression model on FULLCOST |
| ms_fcinter | BEST12 | Intercept term from SIDR log linear regression model on FULLCOST |
| ms_fcxfrn | BEST12 | Coefficient for variable XFRN (transfer in) from SIDR log linear regression model on FULLCOST |
| ms_fcxfro | BEST12 | Coefficient for variable XFRO (transfer out) from SIDR log linear regression model on FULLCOST |
| ms_lage | BEST12 | Coefficient for variable Age from SIDR log linear regression model on BEDDAYS |
| ms_lcomben | BEST12 | Coefficient for variable Comben from SIDR log linear regression model on BEDDAYS |
| ms_ldeath | BEST12 | Coefficient for variable Death from SIDR log linear regression model on BEDDAYS |
| ms_lgender | BEST12 | Coefficient for variable Gender from SIDR log linear regression model on BEDDAYS |
| ms_linf | BEST12 | Coefficient for variable Infant from SIDR log linear regression model on BEDDAYS |
| ms_linter | BEST12 | Intercept term from SIDR log linear regression model on BEDDAYS |
| ms_lmar | BEST12 | Coefficient for variable Marital from SIDR log linear regression model on BEDDAYS |
| ms_lmarcomben | BEST12 | Coefficient for variable comben * age from SIDR log linear regression model on BEDDAYS |
| ms_lxfrn | BEST12 | Coefficient for variable XFRN (transfer in) from SIDR log linear regression model on BEDDAYS |
| ms_lxfro | BEST12 | Coefficient for variable XFRO (transfer out) from SIDR log linear regression model on BEDDAYS |
| ms_vcage | BEST12 | Coefficient for variable Age from SIDR log linear regression model on INCCOST |
| ms_vccomben | BEST12 | Coefficient for variable Comben from SIDR log linear regression model on INCCOST |
| ms_vcdays | BEST12 | Coefficient for variable Bed days from SIDR log linear regression model on INCCOST |
| ms_vcdeath | BEST12 | Coefficient for variable Death from SIDR log linear regression model on INCCOST |
| ms_vcgender | BEST12 | Coefficient for variable Gender from SIDR log linear regression model on INCCOST |
| ms_vcinter | BEST12 | Intercept term from SIDR log linear regression model on INCCOST |
| ms_vcxfrn | BEST12 | Coefficient for variable XFRN (transfer in) from SIDR log linear regression model on INCCOST |
| ms_vcxfro | BEST12 | Coefficient for variable XFRO (transfer out) from SIDR log linear regression model on INCCOST |

### Permanent regression coefficient reference table fields for MS-DRGs, by MTF peer group

Separate table in the source. Not merged into the MTF coefficient list above.

| SAS Name | Format | Derivation |
| --- | --- | --- |
| msdrg | Char 3 | MEDICARE SEVERITY DIAGNOSIS RELATED GROUP (MS-DRG) |
| Peergrp | Char 1 | Peer Group |
| ms_pdage | BEST12 | Coefficient for variable Age from SIDR Peer Group logistic regression model on DEATH |
| ms_pdcomben | BEST12 | Coefficient for variable Comben from SIDR Peer Group logistic regression model on DEATH |
| ms_pddays | BEST12 | Coefficient for variable Bed days from SIDR Peer Group logistic regression model on DEATH |
| ms_pdgender | BEST12 | Coefficient for variable Gender from SIDR Peer Group logistic regression model on DEATH |
| ms_pdinter | BEST12 | Intercept term from SIDR Peer Group logistic regression model on DEATH |
| ms_pdmar | BEST12 | Coefficient for variable Marital from SIDR Peer Group logistic regression model on DEATH |
| ms_pfcage | BEST12 | Coefficient for variable Age from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfccomben | BEST12 | Coefficient for variable Comben from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfcdays | BEST12 | Coefficient for variable Bed days from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfcdeath | BEST12 | Coefficient for variable Death from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfcgender | BEST12 | Coefficient for variable Gender from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfcinter | BEST12 | Intercept term from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfcxfrn | BEST12 | Coefficient for variable XFRN (Transfer in) from SIDR Peer Group log linear regression model on FULLCOST |
| ms_pfcxfro | BEST12 | Coefficient for variable XFRO (Transfer out) from SIDR Peer Group log linear regression model on FULLCOST |
| ms_plage | BEST12 | Coefficient for variable Age from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plcomben | BEST12 | Coefficient for variable Comben from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_pldeath | BEST12 | Coefficient for variable Death from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plgender | BEST12 | Coefficient for variable Gender from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plinf | BEST12 | Coefficient for variable Infant from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plinter | BEST12 | Intercept term from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plmar | BEST12 | Coefficient for variable Marital from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plmarcomben | BEST12 | Coefficient for variable Marital * Comben from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plxfrn | BEST12 | Coefficient for variable XFRN (transfer in) from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_plxfro | BEST12 | Coefficient for variable XFRO (transfer out) from SIDR Peer Group log linear regression model on BEDDAYS |
| ms_pvcage | BEST12 | Coefficient for variable Age from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvccomben | BEST12 | Coefficient for variable Comben from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvcdays | BEST12 | Coefficient for variable Bed days from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvcdeath | BEST12 | Coefficient for variable Death from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvcgender | BEST12 | Coefficient for variable Gender from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvcinter | BEST12 | Intercept term from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvcxfrn | BEST12 | Coefficient for variable XFRN (transfer in) from SIDR Peer Group log linear regression model on INCCOST |
| ms_pvcxfro | BEST12 | Coefficient for variable XFRO (transfer out) from SIDR Peer Group log linear regression model on INCCOST |

### Permanent SIDR norms fields for MS-DRGs

The 21 February 2012 revision removed the MS_ prefix on these output names. Coefficient names in the reference tables were not part of that sentence. Output names below are as printed, without an MS_ prefix.

| Label Name | SAS Name | Format | Source Variables | Derivation |
| --- | --- | --- | --- | --- |
| MS-DRG Bed Days Civ Norm | CNORDAYS | N(5.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |
| MS-DRG Bed Days MTF Norm | NORMDAYS | N(5.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |
| MS-DRG Bed Days MTF Peer Norm | PNORDAYS | N(6.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |
| MS-DRG Deaths Civ Norm | CNORDETH | N(8.6) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients, with odds converted to probability |
| MS-DRG Deaths MTF Norm | NORMDETH | N(8.6) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients, with odds converted to probability |
| MS-DRG Deaths MTF Peer Norm | PNORDETH | N(8.6) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients, with odds converted to probability |
| MS-DRG Full Cost MTF Norm | NORMFULL | N(9.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |
| MS-DRG Full Cost MTF Peer Norm | PNORFULL | N(9.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |
| MS-DRG Variable Cost MTF Norm | NORMVAR | N(9.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |
| MS-DRG Variable Cost MTF Peer Norm | PNORMVAR | N(9.2) | Temporary SIDR norms processing fields and SIDR Norms regression coefficients | Exponentiated sum of products of temporary variables and regression coefficients |

Civilian death and bed-day norms in that output list (CNORDAYS, CNORDETH) are the NHDS side of the model. MTF norms are NORMDAYS, NORMDETH, NORMFULL, and NORMVAR. Peer norms are the PNOR* / PNORMVAR names.

## Appendix B — MEPRS norms, carried rules

Source: Medical Expense and Performance Reporting System (MEPRS). Source file format: SAS data set. Scope: FY2003 to present.

Time slicing:  Records are to be analyzed by FY to create normative estimates of bed days per available inpatient  and total inpatient cost per bed day for the MHS and its facility peer groups.  Cost norms for current and future years will be created by inflating the cost norms from the most recent historical year.

Norms will be estimated annually. Only records of DMISIDs that are associated with an approved inpatient facility peer group for a given fiscal year in the DMISID table will have norms applied.

The MEPRS norms file for each FY is saved in the [blank in source] for merges with subsequent data feeds and retrofits.

Record-level estimates from the MEPRS norms reference file for each FY will be merged into the MEPRS file for that FY or monthly feed, and then used to create normative values for the number of clinical bed days and inpatient costs associated with each inpatient work center within each inpatient MTF, in accordance with the [blank in source] and M2 MEPRS table functional specifications.  Bed day norms will be calculated and applied to all ‘A’ accounts (inpatient wards) and ‘DJ’ accounts (intensive care units).  Inpatient cost norms will be calculated and applied to all ‘A’ accounts.

### MEPRS norms reference file fields

| SAS Name | Label | Format | Derivation |
| --- | --- | --- | --- |
| PGP | Peer Group | C(1) | Values 1-4 derived from DMISID Table |
| DMISID | DMISID | C(4) | none |
| MEPR3 | Third Level MEPRS Code | C(3) | First three characters of MEPRS 4th level code |
| EXBMNORM | Total Inpt Cost / Bed Day MTF Norm | N(11.2) | MHS cost per Bed Day by MEPR3 |
| EXBPNORM | Total Inpt Cost / Bed Day MTF Peer Norm | N(11.2) | Peer group cost per Bed Day by MEPR3 |
| OBDMNORM | Bed Days / Avail Inpt MTF Norm | N(9.3) | CHCS Bed Days per available inpatient by MEPR3 |
| OBDPNORM | Bed Days / Avail Inpt MTF Peer Norm | N(9.3) | Peer group CHCS Bed Days per available inpatient by MEPR3 |

### MEPRS file norm fields

The peer cost formula in the source says MEPRS Days, not MEPRS Bed Days. The MTF cost formula says MEPRS Bed Days. I did not reconcile them.

| SAS Name | Label | Format | Derivation |
| --- | --- | --- | --- |
| EXPMTF | Total Inpt Cost, MTF Norm | N(11.2) | EXBMNORM*MEPRS Bed Days |
| EXPPEER | Total Inpt Cost, MTF Peer Norm | N(11.2) | EXBPNORM*MEPRS Days |
| OBDMTF | Bed Days, MTF Norm | N(9.3) | OBDMNORM*Avail Inpt FTEs |
| OBDPEER | Bed Days, MTF Peer Norm | N(9.3) | OBDPNORM*Avail Inpt FTEs |

MEPRS Norms Reference Tables will be placed in the [blank in source] for each FY, containing the norms to be placed in selected DMISID records for each FY.  These tables will be used to place norms in individual records in subsequent data feeds and retrofits of the MEPRS table.

## Appendix C — DMISID norms, carried rules

Sources named in the appendix:

- Defense Medical Information System ID (DMISID)
- DMISID Norms Reference Table
- Standard Ambulatory Data Record (SADR, FY 05-09) OR Comprehensive Ambulatory/Professional Encounter Record (CAPER, FY10+)
- Standard Inpatient Data Record (SIDR)
- Civilian Cost Survey from the Medical Group Management Association, FY05-09
- The Comparative Performance of US Hospitals from Thomas Reuters, FY05-09
- Medical Expense and Performance Reporting System (MEPRS)
- TRICARE Encounter Data Institutional (TED-I)
- TRICARE Encounter Data Non-Institutional (TED-NI)

Source file format: SAS data set. Scope: FY2003 to present. Records are analyzed by FY to create normative estimates of costs per APG, total RVU, and RWP weight for the MHS and its facility peer groups. Only records of DMISIDs associated with an approved facility peer group have norms applied. Record-level estimates from the DMISID norms reference file for each FY are merged into the DMISID file for that FY.

### DMISID norms reference file fields

| SAS Name | Label | Format | Derivation |
| --- | --- | --- | --- |
| PGP | Peer Group | C(1) | Appendix G |
| APGMTF | Cost per APG Wt MTF Norm | N(8.2) | FY05-FY09: Mean MHS cost per APG |
| APGPEER | Cost per APG Wt MTF Peer Norm | N(8.2) | FY05-FY09: Mean MHS peer group cost per APG |
| RVUMTF | Cost per RVU Wt MTF Norm | N(8.2) | Mean MHS cost per Total RVU |
| RVUPEER | Cost per RVU Wt MTF Peer Norm | N(8.2) | Mean MHS peer group cost per Total RVU |
| RVUCIV | Cost per RVU Wt Civ Norm | N(8.2) | Mean civilian cost per Total RVU |
| RVUMC | Cost per RVU Wt Civ MC Norm | N(8.2) | Mean civilian managed care cost per Total RVU |
| RWPMTF | Cost per RWP Wt MTF Norm | N(8.2) | Mean MHS cost per RWP. FY09 and forward: RWPs are based on MS-DRG. |
| RWPPEER | Cost per RWP Wt MTF Peer Norm | N(8.2) | Mean MHS peer group cost per RWP. FY09 and forward: RWPs are based on MS-DRG. |
| RWPCIV | Cost per RWP Wt Civ Norm | N(8.2) | Mean civilian cost per RWP. FY09 and forward: RWPs are based on MS-DRG. |
| RWPMC | Cost per RWP Wt Civ MC Norm | N(8.2) | Mean civilian managed care cost per RWP. FY09 and forward: RWPs are based on MS-DRG. |

Note printed under that table: (1) FY09 and forward: Total RVUs are based on Enhanced Total RVU (RVU_ET). Previously, Total RVUs were the sum of Organizational Work RVU (OWRVU) and PPS Facility RVU (PPSFRVU). (2) FY10 and forward: APG is no longer available on CAPER.

The peer-group derivation cell says Appendix G. Version 2.00.00 re-numbered the appendices. Peer groups are Appendix E in the same document. The cell was not updated.

DMISID Norms Reference Tables will be placed in the MDR for each FY, containing the norms to be placed in selected DMISID records for each FY.  These tables will be used to place norms in individual records in subsequent data feeds and retrofits of the DMISID table.

## Appendix D — TRICARE Enrollment File norms, carried rules

Sources: DMISID; Pharmaceutical Detail Transaction Service (PDTS); SADR (FY 05-09) or CAPER (FY10+); SIDR; TED-I; TED-NI.

Source file format: SAS data set. Scope: based on current fiscal year. Records are analyzed by fiscal year to create normative estimates of bed days, admissions, RVUs, variable costs, and full costs per enrollee per month. Norms are estimated annually. The enrollment norms file for each FY is saved in the MDR for merges with subsequent TEF feeds and retrofits. Record-level estimates are merged into the TRICARE Enrollment file for that FY.

Only records of TRICARE Prime enrollees enrolled at DHP-funded enrollment sites such as fixed MTFs and Managed Care Support Contractors (MCSC) for which there is reasonably complete cost and workload data will be used to create and apply enrollment norms.  This will exclude Navy afloat, enrollees to Army TO&E facilities, Coast Guard enrollment sites, and USFHP enrollees.  Only records from enrollment DMISIDs that are associated with an approved peer group in the DMISID table, in addition to Regional MCSC enrollment IDs will be included.

Enrollment records with missing and unpredictable values for gender, marital status, age, or other variables used to differentiate normative values will not have norms applied to those specific records.

### Enrollment norms reference file fields

| MDR Field | SAS Name | Format | Notes |
| --- | --- | --- | --- |
| Active Duty Married | ADMAR | $1 | FY05-FY09: Y=Active Duty (comben=4) and Married; else N=Not Active Duty Married. Deleted beginning in FY10. |
| Age Group | AGEGP | $1 | A=0 to 4, B=5 to 14, C=15 to 17, D=18 to 24, E=25 to 34, F=35 to 44, G=45 to 64, H=65 and over. |
| Common Beneficiary Group | COMBEN | $1 | FY10+: 1 = Dependent of Active Duty/Guard; 2 = Retired; 3 = Dep of Retired or Survivor, Other, Unknown; 4 = Active Duty and Guard |
| Marital Status | MARITAL_STATUS | $1 | FY10+: S=Single; M=Married |
| Gender | GENDER | $1 | F=Female M=Male |
| Peer Group | PGP | $1 | Values 1-4 and A-D and M derived from DMISID Table |
| Bed Days MHS Norm | DAYSPER | N(8.6) | Normal Bed Days per enrollee per month |
| Dispositions MHS Norm | DISPPER | N(8.6) | Normal Admissions per enrollee per month |
| Full Cost MHS Norm | FCOSPER | N(8.2) | Normal Full Cost per enrollee per month |
| RVUs MHS Norm | RVUSPER | N(9.4) | Normal RVUs per enrollee per month. FY08 RVUs are SIMPLE. FY09 and forward are TOTAL RVUs based on Enhanced Total RVU (RVU_ET) for direct care part and Total RVU (TOTRVU) for purchased care. |
| Variable Cost MHS Norm | VCOSPER | N(8.2) | Normal Variable Cost per enrollee per month |
| Bed Days MHS Peer Norm | PDAYSPER | N(8.6) | Normal Bed Days per enrollee per month by peer group |
| Admissions MHS Peer Norm | PDISPPER | N(8.6) | Normal Admissions per enrollee per month by peer group |
| Full Cost MHS Peer Norm | PFCOSPER | N(8.2) | Normal Full Cost per enrollee per month by peer group |
| RVUs MHS Peer Norm | PRVUSPER | N(9.4) | Normal RVUs per enrollee per month by peer group. FY08 RVUs are SIMPLE. FY09 and forward are TOTAL RVUs based on Enhanced Total RVU (RVU_ET) for direct care part and Total RVU (TOTRVU) for purchased care |
| Variable Cost MHS Peer Norm | PVCOSPER | N(8.2) | Normal Variable Cost per enrollee per month by peer group |

The peer-group note on that table still says values 1-4 and A-D and M. Appendix E, for FY08 and forward, does not. ADMAR is printed as deleted beginning in FY10. I left the row in this extract because it is in the 2012 table, not because it is a current field.

Enrollment Norms Reference Tables will be placed in the MDR for each FY, containing the norms to be placed in selected TRICARE Prime enrollment records for each FY.  These tables will be used to create norms in individual records in subsequent data feeds into the TEF, as well as retrofits of the TEF.

## Appendix E — Peer groups, carried rules

Sources: SIDR; SADR (FY 05-09) or CAPER (FY10+); DMISID Table. Source file format: text files. Scope: FY2003 to present.

Time slicing:  Records are to be analyzed by FY to create normative estimates for DMISID Peer Groups.  Peer Groups are assigned to Clinics and Hospitals by either Ambulatory Patient Groups FY05-FY10 (APGs), Total Enhanced RVUs (FY11+) or Relative Weighted Products (RWPs), respectively.

Only records of ambulatory encounters and inpatient direct care that have values for RWP, Total Enhanced RVUs or APG, for a given FY and are identified with a Branch of Service Authority not equal to D; or DMISIDs that are identified as a Managed Care Support Contractor will have the DMISID Peer Group assigned.

The DMISID peer group norms file for each FY is saved in the [blank in source] for merges with subsequent data feeds and retrofits. Record-level estimates are merged into the DMISID peer group file for that FY. The reference table defines peer groups used in the MEPRS, SIDR, enrollment, and DMISID norms.

### DMISID peer group norms reference file fields

| SAS Name | Label | Format | Derivation |
| --- | --- | --- | --- |
| PEERGRP | Peer Group | C(1) | FY07: Values 1-4, A-D, M 1= Large Hospitals 2=Medium Hospitals 3=Small Hospitals 4=Tiny Hospitals A=Large Clinics B=Medium Clinics C=Small Clinics D=Tiny Clinics M=MCS Contractor FY08 and forward: Values 1-3, A-C, M 1=Large Hospitals 2=Medium Hospitals 3=Small Hospitals A=Large Clinics B=Medium Clinics C=Small Clinics M=MCS Contractor |
| DMISID | DMIS ID | C(4) | none |

DMISID Peer Group Norms Reference Tables will be placed in the [blank in source] for each FY.

No numeric cut points (RWP or RVU thresholds) are printed in Version 2.00.02. The labels are printed. The thresholds are not.

## Format note the configurators do not agree on

Several permanent fields use SAS-style formats such as N(5.2), N(6.2), N(8.6), N(9.2), N(8.2), N(11.2), N(9.3), and N(9.4). The 2012 capping sentence says that if a calculated permanent SIDR norms field goes over its format limit, nines are filled into the field. It does not say whether N(9.2) means a SAS width of 9, which includes the decimal point, or nine digits before the decimal. Both readings are in use on the sustainment team. This extract does not pick one.

## Open questions for the committee — not decisions

1. The source still names TMA as the directing authority. TMA is not the agency we deliver to now. The extract does not substitute a name.
2. Whether private-sector benchmarks stay on the 'no less frequently than every 2 years' sentence, or move to an annual MGMA refresh, is open. Appendix C limits the MGMA cost survey and the Thomas Reuters hospital comparison to FY05-09. The general source list still names the Solucient Sourcebook without a closing year.
3. Whether FY2026 norms should be attached to the MDR SIDR product or retargeted to the MHS GENESIS Admission Bulk Data Extract is open in this extract. I have not made that change.
4. The 19 November 2025 DHA outpatient release states an FY2024-to-FY2025 O&M factor of 3.38 percent for specified reimbursement categories. The 2012 specification says to use approved inflation factors and does not publish a series. I did not apply 3.38 percent to anything in this extract.
5. CMS-DRG coefficient rows, the empty SAS name in that retired block, peer-group codes 4 and D, ADMAR, and APG cost fields for years after FY2009 are all still visible in the 2012 file in one place or another. Which of them remain in a current specification is a committee decision.
6. The `ms_lmarcomben` derivation says comben times age. The temporary-field table says MAR_COMBEN is MAR times COMBEN. Both sentences are printed above. I did not choose between them.
7. Service authority code D is excluded by the peer-group filter, with an 'or' for MCSC DMISIDs. The 2012 text does not define code D. I did not gloss it.
8. WWR is in the general source list. I have no instruction in the 2012 file on whether WWR is an estimation input for a current fiscal year.

End of extract. Figures for a 2026 test cohort, if the committee orders one, are not in this file.
