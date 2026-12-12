# Data Protection Officer briefing
# Fosterchester Medical Centre — subject access baseline and current law

From: Marian Lambert, Data Protection Officer, Ferguson, Williams and Hussain
To: Wendy Elliott, Practice Manager
Date: 31 March 2026
Status: Use this briefing, with statutory_parameters.json, as the legal and arithmetic standard for the June policy. It overrides the 2019 template wherever they differ. It is not a finished policy.

The practice is the controller for the patient and staff records it holds. My appointment as external Data Protection Officer does not move that accountability. The practice will not pass a request on to another controller. The applicant does not have to give a reason.

## 1. Which route a row is on

Use access_request_log_2025-26.csv. Dates are YYYY-MM-DD. A blank fee is zero. A blank flag is not a yes.

Reporting year: requests received from 1 April 2025 to 31 March 2026 inclusive. Census point: the end of 31 March 2026. Classify by received_date, not by logged_date or closed_date. Count how many rows in the export fall outside that window and exclude them from every other figure.

For year rows, apply these tests in order.

1. route POLICE. A police disclosure. Not a subject access request. Do not cite section 45 of the Data Protection Act 2018 as the practice's power. The crime-prevention exemption in Schedule 2 may permit disclosure. It does not compel it, and it is not a substitute for a court order where one is required.
2. route AMRA. A commissioned report under the Access to Medical Reports Act 1988. Not a subject access request. A professional fee charged to the commissioning organisation is lawful. Report the count and the fee total on their own line. Do not net those fees against subject access fees, and do not call them a subject access compliance failure.
3. subject_group deceased, or route AHRA. An Access to Health Records Act 1990 application, even if reception typed SAR in the route column. Keep these out of the living-person rate.
4. Everything else with route SAR is a living-person subject access request. This includes patients, children, representatives and a member of staff asking for their own employment record. Staff requests are not a separate rate.

Within living-person subject access requests:

- outcome withdrawn: count as withdrawn, then exclude from the in-scope population.
- outcome duplicate, or duplicate_of filled in: count as a duplicate, then exclude from the in-scope population.
- the rest are in-scope.

Ignore staff_marked_on_time completely. It is a 30-day spreadsheet flag. It is wrong on some rows and accidentally right on others. Do not invert it. Do not publish it.

## 2. Living-person clock

Use one method for the whole year, including requests received before Article 12A commenced on 5 February 2026. That is the reconciliation standard for this baseline, so the year is comparable. The policy should still say that Article 12A is the statutory statement of the time limit from 5 February 2026.

A working day is Monday to Friday, excluding the England and Wales bank holidays listed in statutory_parameters.json. Do not use Scottish holidays.

Statutory start:

- If id_required is not Y, the start is received_date. Receipt on a weekend or bank holiday still starts the clock that day.
- If id_required is Y, the practice may postpone the start only where identity was requested promptly and was actually waited for.
- Prompt means id_requested_date falls on or before the third working day after received_date. Do not count the day of receipt itself.
- If the request for identity was prompt and id_received_date is filled, the start is id_received_date.
- If the request for identity was prompt, id_received_date is blank, and closed_date is blank, the request is identity outstanding. Stop. Do not also test clarification, and do not call it late or on time.
- In every other identity case (asked for late, never asked for, or asked for promptly but never received, and the request was closed anyway), the start remains received_date. A late request for identity does not restart the clock.

After the identity test, a request is clarification outstanding if clarification_type is scope, clarification_requested_date is filled, clarification_received_date is blank, and closed_date is blank. Exclude it from the rate. A question about format is not this case, and it does not pause the clock.

Pause days, only where clarification_type is scope and both clarification dates are filled: the number of days from the request date to the receipt date, inclusive. That is the difference in days plus one. The Information Commissioner's published example is the same arithmetic: a clock stopped from 15 May until 18 May is four days. Add those days at step 3 below. Do not pause for format.

Due date, in this order. Do not change the order.

1. Take the corresponding date N months after the statutory start: the same day-of-month, or the last day of the month if that day does not exist. N is 1 unless a valid extension applies, in which case N is 3. An extension is calculated as three months from the statutory start, not as two months added to the already-rolled one-month date.
2. If that date is a Saturday, Sunday or a bank holiday in the parameters file, move forward to the next working day.
3. Add the pause days. If there is no scope pause, add zero.
4. If the result is a Saturday, Sunday or a bank holiday, move forward to the next working day.

Illustration only, and not a row in the export. A request received on Monday 8 June 2026 has a corresponding date of Wednesday 8 July 2026. If scope clarification is requested on Tuesday 9 June 2026 and received on Friday 12 June 2026, the pause is four days. 8 July plus four days is Sunday 12 July, which moves to Monday 13 July 2026. The third working day after Monday 8 June 2026 is Thursday 11 June 2026. An identity request on 11 June is prompt. One on Friday 12 June is not.

A further published check, also not a row in this export: a request received on 31 January runs to 28 February, or 29 February in a leap year, and then to the next working day if that date is a weekend. 2026 is not a leap year.

Extension. complex_or_numerous must be Y, and extension_notified_date must be filled and must fall on or before the one-month due date produced by the four steps above. A notice on that date is in time. If the flag is Y but the notice is missing or later, the extension is invalid, N stays 1, and the request counts toward "extensions relied on without a valid in-time notice". Count that failure among in-scope requests that are not identity outstanding and not clarification outstanding. Workload, leave and a blanket rule are not grounds for an extension. Tell the person the reasons.

Then place each remaining in-scope request in one bucket:

- closed_date blank and due date after 31 March 2026: in progress. Exclude from the rate.
- closed_date blank and due date on or before 31 March 2026: late. An open request whose deadline is the census day is already late at the end of that day.
- closed_date on or before the due date: on time.
- closed_date after the due date: late.

A refusal, a partial disclosure, a redirection and a full disclosure are all closed for this test if closed_date is filled. On time does not mean the disclosure was safe.

The in-scope count is identity outstanding, plus clarification outstanding, plus in progress, plus on time, plus late. Those five must add up. The performance denominator is on time plus late. The on-time rate is on time divided by the denominator, times 100, shown to one decimal place, with halves rounded up.

## 3. Other figures to calculate from the same in-scope rows

Count these even where the request was on time. Identity outstanding and clarification outstanding rows in this export do not carry these flags; count them across the in-scope population.

- Unlawful fees on living-person subject access requests: the sum of fee_gbp where the fee is greater than zero and fee_reason is not further_copy. Show pounds and pence.
- Lawful further-copy fees: the sum of fee_gbp where fee_reason is further_copy. A genuine second copy of the same disclosure may bear a reasonable administrative charge. Do not add it to the unlawful total, and do not treat it as making the first copy chargeable.
- original_released = Y.
- third_party_unredacted = Y.
- channel verbal, and logged_date is not the same day as received_date.
- requester_type insurer and outcome disclosed. A redirection is not a disclosure.
- subject_group child_under_16, competence_recorded gillick_competent, requester_type parent, child_views_sought N, and outcome disclosed or partial.
- subject_group young_person_16_17, authority_adequate N, and outcome disclosed or partial.

Access to Health Records Act rows, year only:

- Start date is received_date, unless id_requested_date falls within 14 days beginning with received_date (the application day is day one, so the request must be on or before received_date plus 13 days) and id_received_date is filled. In that case the start is id_received_date. Those two columns, on an AHRA row, are the section 3(6) further-information exchange. Do not apply the three-working-day identity rule or the UK GDPR pause.
- If records_all_within_40_days is Y, the period is 21 days beginning with the start date. The due date is the start date plus 20 days. Otherwise the period is 40 days beginning with the start date, and the due date is the start date plus 39 days.
- No weekend roll-forward.
- On time if closed_date is on or before the due date. Otherwise late. If a row were still open, use the same census rule as for subject access and show it separately. Report the count, the on-time count, the late count, the sum of every fee_gbp (all of it unlawful), and the count of original_released = Y.

## 4. What the policy must say about the law

Living-person right of access. UK GDPR Articles 12, 12A and 15, read with the Data Protection Act 2018. The person is entitled to confirmation, a copy, and the accompanying information: purposes, categories, recipients, retention or the criteria for it, the relevant rights, the right to complain, the source where the data was not collected from them, relevant automated decision-making, and transfer safeguards. An electronic request is answered in a commonly used electronic form unless they asked for something else. Explain abbreviations. The right is to personal data. Providing the clinical documents is usually the practical way to do that. Do not release the original record, including to someone leaving the UK. A copy may go. Article 15(4) protects other people's rights.

A request may be verbal or written, including by social media. It need not mention subject access or a statute, and it need not use the form. Log it on the day it is made, including when it arrives outside the SAR inbox.

Identity. Ask only where there is reasonable doubt, and only for what is necessary and proportionate. Do not routinely demand a passport from someone the practice already knows. Check a representative's authority separately. A health and welfare lasting power of attorney must be registered and in scope. A property and financial lasting power of attorney is not authority for the health record. A lasting power of attorney does not continue after death. A next of kin has no automatic right. A court deputy or guardian needs the order inspected.

Children, England. The right belongs to the child. Assess understanding. Gillick competence is the usual description. Do not apply a universal age cut-off, and do not import Scotland's age-12 presumption. A competent child may act, or may authorise a parent. If the child is not competent, a person with parental responsibility may usually act, unless it is not in the child's best interests. Parental responsibility is in the Children Act 1989, not a misspelt short title. Foster parents do not ordinarily have it. A 16 or 17 year old generally exercises the right themselves. A parent needs authority.

Fees. The ordinary subject access request, including a copy of the GP record, is free. The old routine medical-record fee must not appear. A reasonable administrative fee is available only for a manifestly unfounded or excessive request, instead of refusing it, or for a further copy. There is no flat tariff and no volume threshold. Manifestly unfounded means no genuine intention to exercise the right, or clear malicious intent. Manifestly excessive means clearly unreasonable after a proportionate look at the circumstances. Volume, litigation or an earlier request is not enough on its own. The practice bears the burden. Do not use a late fee demand to buy time.

Search. Article 15(1A): a reasonable and proportionate search. Treated as effective from 1 January 2024. Record systems, date range and why any further search was not proportionate. This is not a ground for skipping Lloyd George envelopes, archived records or processor-held data, and it is not a ground for refusing the request. Do not cite section 8(2)(a) of the Data Protection Act 1998, disproportionate effort as a refusal ground, or the July 2017 Subject Access Code of Practice.

Serious harm. Schedule 3 paragraph 5 restricts Article 15(1) to (3) only so far as disclosure would be likely to cause serious harm to the physical or mental health of the person or anyone else. Mere upset is not the test. Obtain a health professional's opinion where the controller is not itself making that clinical judgement. The statutory relevant period for relying on an opinion is six months. Re-consult sooner if circumstances change. Release the unaffected parts. Explain the restriction unless explaining would itself be likely to cause that harm, and still point the person to the complaint route. There is no general rule that reasons are never given.

Third parties. Schedule 2 paragraph 16 and Article 15(4). Consider consent, or whether disclosure without consent is reasonable. Redact rather than withhold the whole record. A health professional identified while acting professionally is not the same as a relative's or another patient's confidential information. A second person checks the bundle before Caldicott sign-off. Healthcare subject access bundles are usually high risk. The Warrington and Halton reprimand of 27 May 2022 is the reason. Article 35 requires a DPIA where processing is likely to result in high risk. Not every request needs its own DPIA. Wendy Elliott owns the screening, with my advice, before any further bulk-export or automated-redaction change.

Insurers and reports. An insurer's underwriting or claims request is not a solicitor's subject access request. Use the Access to Medical Reports Act 1988, limited to the agreed scope, with the patient's right to see the report first. A solicitor with the patient's written authority follows the ordinary free subject access route, unless what is asked for is a new report or an interpretation. Section 184 of the Data Protection Act 2018 already makes enforced subject access to a health record a criminal offence. Do not describe that as a clause which is still awaiting commencement. If a request looks like enforced subject access, stop and refer it to me.

Deceased patients. Access to Health Records Act 1990, not UK GDPR. Personal representative, or a person who may have a claim arising out of the death, and then only for information relevant to the claim. Records made on or after 1 November 1991, plus earlier entries needed to make later entries intelligible. Serious harm, third-party information and the deceased's known wishes can still restrict access. Time limits and the no-fee rule are in section 3 and in the parameters file. Explain terms that are not intelligible.

Breach notification. A late subject access request is not automatically a reportable personal-data breach. Sending the wrong patient's notes, leaving another person's confidential information in the bundle, or disclosing more than was asked for, may be. Assess without undue delay. Where feasible, notify the Information Commissioner within 72 hours of becoming aware, unless the breach is unlikely to result in a risk. Do not wait for the complaint response. Article 34 applies if the risk to the person is high. The Staines Health Group reprimand of 16 December 2025 is the published illustration: 23 years sent when five years were requested, and the Commissioner notified outside 72 hours. State that as a standing control. Do not turn it into a confession about a named Fosterchester patient.

Complaints. Appeals against a refusal go to Dr Graeme Hayes. Amber Smith logs access complaints. From 19 June 2026, section 164A requires acknowledgement within 30 days and an outcome without undue delay. That is not a 30-day deadline for the final outcome. The policy is issued on 12 June 2026, so say the acknowledgement duty applies to complaints received on or after 19 June 2026. It is not already in force on the issue date. The right to complain to the Information Commissioner remains. Use the address, helpline and online route in the parameters file. Do not use the retired mailbox.

Retention. Use the GP record rules in the parameters file. State both the online Code's 100-year figure for de-registered records whose reason is unknown and the primary care schedule's "under review, no destruction at present". The operative rule is: do not destroy. Do not use the 8-year adult period or a child's 25th or 26th birthday to cut down the longitudinal GP record. Do not invent a maternity destruction number. Do not destroy a record while an access request is open.

Comparators. Say whether the recalculated on-time rate is above or below the 59% figure in the University Hospital of Southampton NHS Foundation Trust reprimand of 25 March 2024, for 1 August 2022 to 1 July 2023. Do not cite United Lincolnshire's reported 32% as a reliable benchmark. The Information Commissioner questioned it, including because deceased-record requests had contaminated the statistics.

Equality. Use the nine Equality Act 2010 characteristics: age, disability, gender reassignment, marriage and civil partnership, pregnancy and maternity, race, religion or belief, sex, and sexual orientation. Keep offending background and trade union membership as additional considerations. Do not collapse sex and gender reassignment into the single word "gender".

Caldicott decisions remain clinical and confidentiality judgements for Dr Graeme Hayes as Caldicott Guardian, with Dr Antony Burns as the clinical lead and information asset owner for the health record. Neither of those role statements is a finding about any individual request.
