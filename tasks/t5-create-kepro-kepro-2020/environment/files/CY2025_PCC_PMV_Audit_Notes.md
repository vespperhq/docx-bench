# PCC Plan performance measure validation — onsite notes

**To:** Dana Walker, Project Director, IPRO MassHealth engagement  
**From:** Lisa Booth, CHCA, MPH, Lead PMV Auditor, Nguyen and Sons  
**Date:** March 14, 2025  
**Re:** Calendar year 2025 review of the MassHealth Primary Care Clinician Plan, measurement year 2024  
**Copy:** Trevor Macdonald (ISCA support); Sean Hudson (workpaper)

These notes are the narrative behind the rate-lock workbook dated March 11, 2025. They are not the technical report. Counts, ratings, and cutpoints live in the workbook. I have not finished percentage displays, and I am not going to drop a rounded rate into this memo when Sean’s screen prints are already fighting me.

The virtual onsite was March 12, 2025. It was virtual. Desk review ran through January and February. Rate lock was the day before the onsite, which is earlier than I like, but the plan froze the repository and we tested against that freeze.

---

## Plan and systems

The PCC Plan is the primary care case management program run by the Executive Office of Health and Human Services, Office of Medicaid. It is not an MCO. Members’ behavioral health services are managed by the Massachusetts Behavioral Health Partnership, a Beacon Health Options company. That is the branding on the enrollment materials the plan handed us in February. I do not have a later corporate name in the file as of this memo.

Claims and encounters are processed in the Massachusetts Medicaid Management Information System. MMIS captures the fields we need for HEDIS reporting. Standard codes were used in the samples we pulled. I did not find nonstandard codes. Most claims arrive electronically, and the plan could show the edits that catch a paper claim with a missing provider identifier.

Pharmacy claims still come in on the Conduent Pharmacy Online Processing System feed. We looked at the feed because it is part of the plan’s data map. It is not an input to the well-child measures or to Controlling High Blood Pressure. I do not want a pharmacy finding written up as if it moved a rate.

Enrollment is also in MMIS. Continuous-enrollment fields and anchor dates are populated. The HEDIS repository is loaded from MMIS before rates are run. That load is where the duplicate-identifier problem lives. More on that under recommendations.

The supplemental clinical data repository is an approved source. The plan loaded it for Controlling High Blood Pressure. Blood-pressure readings and a slice of the diagnosis history came across cleanly, and the tie-out to the hybrid sample held. The same repository was not loaded for Well-Child Visits in the First 30 Months of Life or for Child and Adolescent Well-Care Visits. Claims alone produced those rates. The specification permits supplemental data. It does not require it. For WCV I still rated the data-source element Partially Met, because an approved source sat unused and the numerator was incomplete relative to data the plan already had. I do not have a bias estimate above one percentage point. I am not going to pretend the element is Met.

Source code. The plan produced the measures with NCQA-certified HEDIS software. I read the measurement year 2024 certification letter. No uncertified custom code touched the rates we validated. That is a strength, and the public phrase is already on the ISCA sheet. Use that phrase. Do not invent a product name I did not put in the letter log.

Staff. The people on the March 12 call could walk the denominator, the numerator, and the retrieval log without being prompted. That is also already a strength phrase on the ISCA sheet.

Race, ethnicity, and language. Plan-submitted updates are still overwritten when the MassHealth enrollment file refreshes. We watched a record flip back to the file value during the systems demo. It does not change the numerators or denominators of the measures in this review. It does block any honest disparity cut of those rates. This is a MassHealth problem, not a plan-calculation problem. The recommendation text is on the log. I do not have a dollar figure, and I do not want one in the report even if someone else does.

## Medical-record over-read

Controlling High Blood Pressure is the hybrid measure. We asked for 30 numerator-positive records. We received 30. All 30 complied with the measurement year 2024 specification. Representative blood pressure was the most recent qualifying reading in the measurement year. Where two readings sat on that date, the plan kept the lowest systolic and the lowest diastolic, which is what the specification wants. Acute inpatient and emergency department readings were not used. A missing reading was not treated as controlled. Agreement was 100 percent, so I am not writing a bias assessment.

Well-Child Visits in the First 30 Months of Life is administrative for measurement year 2024. Child and Adolescent Well-Care Visits is administrative. There is no medical-record over-read for either one. Do not revive the old Well-Child Visits in the First 15 Months hybrid over-read. That measure is retired. The 15-month birthday is still the first birthday plus 90 days, and the 30-month birthday is the second birthday plus 180 days, but the collection method is not hybrid.

Protocol 2 would like two hybrid over-reads. We had one hybrid measure in the set I am prepared to stand behind. I will explain the second over-read as not applicable once EOHHS locks the measure list. I will not invent a second hybrid sample to make the protocol sentence look tidy.

## Measures, as I left them at lock

I am not repeating numerators here. They are on Rate_Build, Final columns. Sean’s Draft_Display_Percent column is a screen print. On at least two rates it truncates. On the 15-to-30-month rate it does not match a half-away-from-zero rounding of the final numerator and denominator. Do not publish the display column.

W30 has two rates. They are not two measures. WCV has a total and three age bands. The 18–21 band is small. Read the denominator before you print a percentage. The total on Rate_Build already includes that band. Do not rebuild the total by adding the bands you decide to show.

Telehealth. The old Adolescent Well-Care Visits worksheet told the plan not to count a visit billed with a telehealth modifier. That instruction is dead for measurement year 2024. The WCV element is rated Met on the point that a visit is not excluded solely for a telehealth modifier or a telehealth place of service. Use the element text. Do not copy the old exclusion sentence into the worksheet.

Follow-up after an emergency department visit for mental illness was still in the locked set on March 11. The behavioral-health tie-out did not hold. Two of thirty test records could not be matched to a follow-up the plan had counted. I rated that element Not Met. If that measure stays in the report, it is not a high-confidence rate, whatever Sean typed on Measure_Summary. Prenatal and Postpartum Care was a candidate only. We did not validate it. I assume EOHHS will tell us, in writing, which of these stay in the PCC volume. Until that writing arrives, the workbook is the lock, and it is messy.

## Prior recommendations — my read, which is not the status

The log has the text, the evidence dates, and a Draft_Status column Sean filled in. I do not accept Draft_Status as the exhibit.

The supplemental-data recommendation has been open since the 2019 review. The repository is live for blood pressure. It is not live for the well-visit measures, and those specifications permit supplemental data. Sean marked the draft status Implemented because the hybrid measure uses the repository. That is not full implementation. There is partial progress, and the evidence date is before the onsite.

The chain-of-custody recommendation from the 2024 report was met before the onsite. The log for the blood-pressure over-read was in the repository on February 3 and we walked all thirty records. I am comfortable calling that one done.

The duplicate-identifier recommendation was not done on March 12. The warehouse rebuild finished on April 9, which is after the onsite and before anyone circulated a draft report. Sean has already marked Draft_Status Implemented because the rebuild is finished “now.” The onsite is the date that matters for a follow-up exhibit. I told him that. The column is still wrong.

The paper-log recommendation was closed in an earlier report. Leave it closed.

The race, ethnicity, and language recommendation is aimed at MassHealth. It was still open on the day of the onsite. It does not belong in a plan follow-up table.

## Quality strategy, as of this memo

The 2022 MassHealth Comprehensive Quality Strategy was submitted to CMS on June 2, 2022. I do not have a later strategy document in the March file. Do not write that an update “will be” made in 2021. That sentence is from an old volume and it is already false. If EOHHS issues a later strategy before the report is finalized, they will have to tell us what to cite. I am not going to guess.

## What the report is, and is not

This review is voluntary performance-measure validation. The plan is a PCCM entity. We are not writing the triennial compliance review, and we are not writing a PIP validation, in this volume. The activity we did perform is the performance-measure validation described in the federal rule for that activity. Protocol 2, February 2023 edition, is what we followed. I have not read a 2026 edition, and I do not want one cited for work we finished in March 2025.

Information-systems work covered membership, claims, the pharmacy feed, the behavioral-health feed, supplemental data, and source code. Fatal flag is N on every component. Nothing in the systems review makes a rate unusable.

## Contributors — for the appendix, if EOHHS wants biographies

**Lisa Booth, CHCA, MPH.** Lead performance measure validation auditor for the calendar year 2025 PCC Plan review. Principal at Nguyen and Sons, an NCQA-licensed HEDIS audit organization. Certified HEDIS Compliance Auditor since 2011. She directed the virtual onsite on March 12, 2025. She holds an MPH from the University of Missouri and is a member of the National Association for Healthcare Quality.

**Dana Walker, M.S., CPHQ.** EQRO project manager for this technical report. Employed by Williams-Cantu and assigned to the IPRO MassHealth engagement since 2023. She has managed Medicaid external quality review products since 2018. She holds a master of science in health services administration.

Trevor Macdonald supported the information-systems review. He is not the lead auditor and he is not the project manager. Sean Hudson built the workbook. Neither of them belongs in the contributor appendix unless EOHHS changes the usual two-name practice.

## Superseded draft — do not paste

Sean asked for a paragraph he could drop into an executive summary if the measure list does not move. I am keeping it here so we can see what we are not filing. It is wrong on the vendor, wrong on the measures, and wrong on the enrollment figure he wants to freeze.

> The Commonwealth has entered into an agreement with Kepro to perform EQR services for the PCC Plan. Kepro validated Well-Child Visits in the First 15 Months of Life (W15), Adolescent Well-Care Visits (AWC), and Controlling High Blood Pressure. The PCC Plan scored above the Quality Compass 95th percentile on the well-child measure. As of December 25, 2024, 49,116 individuals were enrolled. Members’ behavioral health services are managed by the Massachusetts Behavioral Health Partnership, a Beacon Health Options company. In summary, the plan’s measurement and reporting processes were fully compliant with specifications and were methodologically sound.

That paragraph is retired. Do not file it.

## Parking lot

Adam Ramirez at Frazier PLC called Dana on March 13. He does not want the mental-illness follow-up measure explained if it comes out of the volume, and he floated softening the well-care finding so the conclusion can say fully compliant. I told Dana the ratings follow the element library. His longer note, if he writes one, belongs in the counsel tab, not in this memo and not in the report. I am not carrying a dollar figure I have not seen.

— Lisa Booth
