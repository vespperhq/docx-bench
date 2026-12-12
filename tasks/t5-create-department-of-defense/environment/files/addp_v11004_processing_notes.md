# ADDP processing notes — version 1.10.04 baseline

Working extract of the 4 October 2017 current specification (Active Duty Dental Plan for the MHS Data Repository, version 1.10.04). This is source material for the refresh. It is not the publication. Revision-history rows, the claims layout, the provider layout, and the merge table live in `addp_layout_and_decisions.xlsx`. Where this note disagrees with the January 2025 future extract or with that workbook, the Decisions sheet governs.

Prepared by Derek Allen, Gonzalez and Sons, for the MDR sustainment desk. Do not treat bracketed asides as approved text.

## Background (2017 text — superseded if the Decisions sheet supplies a replacement)

The MDR has contained purchased care dental data provided to active duty service members for many years. The activity that has provided these data in the past has been the Military Medical Support Office (MMSO) in Great Lakes, Illinois. A new contract, called Active Duty Dental Plan (ADDP), has been awarded to take over many of the functions done by the MMSO, including processing of claims for Active Duty Service Member (ADSM) dental care. This file specification describes the new data files that will be made available as a result of the change in source of data. MMSO data files will no longer be provided now that the ADDP contract is operational.

## Source

There are two primary feeds provided by the ADDP contractor: a claims feed and a provider feed. The Service Area File is also used as a reference file. The formats of these input files are available in the ICD.

## Transmission (format and frequency)

The data feeds are transmitted monthly according to the rules specified in the ADDP contract. The ICD for the feed is the 15th calendar day of each month.

## Organization and batching

Source data. The first step in MDR processing is to store the raw files in

`/mdr/raw/dental/addp/claims/dyymmdd.txt.Z`

and

`/mdr/raw/dental/addp/provider/dyymmdd.txt.Z`

where “yymmdd” represents the date of the file. Raw batches must be made available, and remain available, to the staff at TMA that will process the raw data.

Output products. The MDR ADDP processor produces the files described in the output-product table of the 2017 specification (claims file, readiness CDR extract, and provider file). Paths and member names are on the Output Products sheet of the workbook. Archival is also required, so that corresponding “apub” and other files (log, aprod, and so on) are loaded into the MDR according to routine operating procedures.

## Receiving filters

Filters are applied to the source data based on rules described in the ADDP contracts.

## Update process

The MDR ADDP files will be updated on a bi-monthly basis.

The raw claims feed comes in at a claim and line item level of detail. The claim ID number and line number identify a unique record. Each claim line can contain multiple line item codes. The MDR processor sorts the records on claim id number, line number, claim paid date, and adjustment code, and collapses the extra line items into one record per line item before the netting process. The raw feed can contain multiple adjustments in each feed (ADJCODE = null, A, B, C, and so on). The processor takes the initial record and all adjustments and sums the dollar fields (net). See the adjustment workpapers for the lines that must be worked in the new appendix. The monthly raw feed is also checked for duplicate non-adjusted, non-rejected records, called an initial claim. A duplicate initial claim is a record with a null adjustment and a null line item rejection code and the same claimid, linenum, claim paid date, claim finalized date, billed amount, and allowed amount. Those duplicates are sent to the dump archive.

To update the fiscal year ADDP file, a new feed is interleaved with the existing database. Each line item is handled under one of four scenarios:

1. Line item is rejected. These line items are sent to the dump archive and are not added to the MDR file. Any records currently in the MDR ADDP that match on claim ID and line item are pulled out of the MDR ADDP and sent to the dump archive.
2. Line item is adjusted. These line items are netted into the MDR ADDP file. Records currently in the MDR ADDP that match on claim ID and line item are updated (amounts netted), and the older version is pulled out and sent to the dump archive. Sort context for the netting pass is claim id number, line number, claim paid date, and adjustment code.
3. Line item is neither rejected nor adjusted, and does not match on claim ID and line item to any record currently in the MDR ADDP. The line item is added to the corresponding fiscal year MDR ADDP file.
4. Line item is neither rejected nor adjusted, but matches on claim ID and line item to a record currently in the MDR ADDP. The incoming record is treated as a resubmit and is sent to the dump archive. The original record is kept. There should be only one initial record at the claim and line item level.

Minimal additional processing occurs, including routine MDR utilities that enhance the content of the data.

Each monthly provider file is a complete replacement of the file of the preceding month. Provider-file rules are in the next section.

## Provider file (Appendix A of the 2017 specification)

The ADDP provider file sent by the ADDP contractor is a full file refresh each month. The initial feed is placed in a SAS dataset, with content and field transformations as specified in the provider layout. Thereafter an update process runs. Each month the feed is compared with the existing MDR dataset on provider tax ID and provider ID.

- If a tax ID and provider ID exist only in the feed, add that record, with the field transformations and additions in the layout.
- If the tax ID and provider ID are in both the feed and the existing MDR dataset, keep the last record observed for that pair, sorted on tax ID, provider id, provider SSN, and processing date.
- If the tax ID and provider ID are in the existing MDR file but not in the feed, retain the existing record, set the provider termination flag, and code the delete month to the last month of feed data in which that tax ID and provider ID was present.

The termination flag is set to “T” when the provider is terminated during the file update. Otherwise leave it blank. Processing date is the date the record was first added to the MDR dataset.

## Field transformations

Several merges are required to prepare the MDR ADDP claims file. An asterisk after the merge file name means existing MDR processing utilities should be used. Business rules for appended fields are in the claims layout or in an appendix named there. The merge list is the Merges sheet. Do not drop the asterisks on Master Person Index and LVM.

## Refresh frequency

Frequency of updates, based on end date of care:

- Current and prior fiscal year: monthly
- All other fiscal years: twice a year, in October and April
- After 5 years, stop processing back fiscal years

## Quality review requirements

A spreadsheet should be maintained that tracks record counts at each data step. Record counts from the raw monthly feeds, including the total billed amount, should be recorded and checked against the end-of-file control in the ingest list. Significant variations in ADDP data should be noted and explored with BEA. The number of claims and the number of records (claim line items) should be accounted for. Record counts of reference files should also be recorded.

File size: record counts should increase as the files are updated.

Proc contents should be reviewed and compared with the specification.

Frequency tabulations should be compared from cycle to cycle for: ACV, adjustment code, adjustment key, age group, beneficiary category, CDT version, CY, CM, FY, FM, DEERS enrollment site, DMISID, ethnic code, patient’s sex, privilege code, race, residence region, residence TNEX region, service, and common beneficiary.

Proc means should be compared from cycle to cycle for dollar amounts: allowed, approved, billed, OHI, and third party liability.

Each month, values in fields that the processor uses to derive other fields, and raw fields that control the flow of processing, should be checked for new or modified values.

Routine feed and file management procedures apply to the MDR ADDP processor.

The FY2025 ingest log is a separate file. Do not paste its analyst notes into the specification. The QC Rules sheet says how to build the cycle-control exhibit.

## Data marts

N/A.

## Special outputs (2017 text — the future extract and the Decisions sheet conflict with this section)

With each ADDP processing cycle, a special output file is prepared: the CDA Dental Readiness Extract. It is due by the 25th of each month. The file consists only of new records from the most recent `/mdr/apub/dental/addp/claims/fyXX/dYYMMDD`. The 2017 extract layout (patient name through DMISID) is not repeated here. Do not assume this section survives the refresh.

## ACV group (Appendix C of the 2017 specification)

For time periods before 1 January 2018, ACV group is derived as follows.

For FY03 and before:

- If ACV = A, D, or E then “PR”
- Else if ACV = G or L then “PL”
- Else if ACV = U then “DP”
- Else if Ben Cat Common = 4 then “R”
- Else “O”

For FY04 and after, still before 1 January 2018:

- If ACV = A, E, H, or J then “PR”
- Else if ACV = B or F then “OP”
- Else if ACV = G or L then “PL”
- Else if ACV = U then “DP”
- Else if ACV = R or V then “O”
- Else if ACV = M or Q then “R”
- Else if Ben Cat Common = 4 then “R”
- Else “O”

The coding schema changed, and not all years may have been processed with the newer letter values. The legacy numeric rules are:

For FY03 and before:

- If ACV = A, D, or E then “1”
- Else if ACV = G or L then “3”
- Else if ACV = U then “4”
- Else if Ben Cat Common = 4 then “5”
- Else “6”

For FY04 and after, still before 1 January 2018:

- If ACV = A, E, H, or J then “1”
- Else if ACV = B or F then “2”
- Else if ACV = G or L then “3”
- Else if ACV = U then “4”
- Else if ACV = R or V then “6”
- Else if ACV = M or Q then “5”
- Else if Ben Cat Common = 4 then “5”
- Else “6”

On and after 1 January 2018, do not use this appendix to derive ACV group. Use the business rule on the acvgroup field in the claims layout. The DEERS ACV element itself is blank-filled after 1 January 2018, as that field’s business rule states.

[Aside, not approved: a side analysis suggested a new ACV group code SR-HOLD when elg_grp is Q. That code is not in the 2017 rules.]
