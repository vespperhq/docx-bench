# External compliance notes

Compiled 8 April 2025 by David Herman, Simmons and Sons (david.herman@simmonssons.com), from primary public sources. These notes are not a pricing schedule. They do not modify `fees.json`, and they are not a substitute for the processor fee guide.

## PCI DSS v4.0.1

PCI SSC describes v4.0.1 as a limited revision with no new or deleted requirements. The clarifications did not postpone the future-dated controls. Those controls took effect on 31 March 2025 and are fully considered in assessments after that date.

A merchant operations note should keep these points distinct:

- Requirement 4.2.1 requires strong cryptography to protect PAN transmitted over open, public networks, including appropriate protocol and certificate controls.
- Requirement 11.3.2 requires passing external ASV scans at least once every three months for applicable in-scope internet-facing systems. Using a hosted payment page is not, by itself, a scan exemption.
- Requirement 6.4.3 covers authorization, integrity, and an inventory of payment-page scripts. Requirement 11.6.1 covers detection of unauthorized changes to payment pages.
- SAQ A is only for an eligible fully outsourced card-not-present arrangement in which the merchant does not electronically store, process, or transmit account data. SAQ A-EP is for eligible outsourced ecommerce in which the merchant website can affect payment security without itself receiving account data. SAQ D for Merchants is the comprehensive route when other merchant SAQ eligibility criteria are not met. Do not treat a hosted checkout as SAQ A without checking eligibility with the acquirer.

Sources: PCI Security Standards Council, “Just published: PCI DSS v4.0.1,” https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1; PCI SSC ecommerce guidance on requirements effective after 31 March 2025, https://blog.pcisecuritystandards.org/coffee-with-the-council-podcast-guidance-for-pci-dss-e-commerce-requirements-effective-after-31-march-2025; PCI DSS v4.0 SAQ A-EP, https://listings.pcisecuritystandards.org/documents/PCI-DSS-v4-0-SAQ-A-EP.pdf.

The processor fee guide, not this note, states the processor’s own non-compliance penalty range. Use that guide for the penalty figure. Do not invent a different monthly amount.

## Visa Acquirer Monitoring Program

Visa’s 2025 fact sheet consolidates the prior VAMP, VFMP, and VDMP programs into the updated Visa Acquirer Monitoring Program. The VAMP ratio is the count of TC40 fraud reports plus TC15 disputes, divided by the count of TC05 settled transactions, for in-scope card-not-present VisaNet activity. It is not a dollar fraud-to-sales ratio. A threshold is met only when both the ratio and the monthly count minimum are met.

For the United States, the fact sheet states:

- Acquirer Above Standard: ratio of at least 0.50 percent and at least 1,500 fraud-plus-dispute counts, from 1 June 2025.
- Acquirer Excessive: ratio of at least 0.70 percent and at least 1,500 counts, from 1 June 2025.
- Excessive Merchant: ratio of at least 2.20 percent and at least 1,500 counts, from 1 June 2025 through 31 March 2026; ratio of at least 1.50 percent and at least 1,500 counts from 1 April 2026.

The 2023 transaction extract has no TC40, TC15, or TC05 indicator. The field `has_fraudulent_dispute` is not a VAMP input. A count ratio or a volume ratio built from that flag must not be labeled a VAMP ratio, and the thresholds above must not be applied to it as if the metrics were the same.

Source: Visa, Visa Acquirer Monitoring Program fact sheet (2025), https://corporate.visa.com/content/dam/VCOM/corporate/visa-perspectives/security-and-trust/documents/visa-acquirer-monitoring-program-fact-sheet-2025.pdf.

## Regulation II

The operative Federal Reserve cap on covered debit interchange is $0.21 plus 0.05 percent of the transaction value, plus a $0.01 fraud-prevention adjustment where the issuer qualifies (12 CFR 235.3 and 235.4). With that adjustment the formula is $0.22 plus 0.05 percent, not a flat 22-cent cap. The small-issuer exemption applies where the issuer, together with affiliates, had assets under $10 billion at the preceding calendar year-end (12 CFR 235.5).

On 25 October 2023 the Board proposed 14.4 cents plus 4 basis points, plus a 1.3-cent fraud-prevention adjustment. That proposal is not the operative cap. The sources below do not identify a final rule replacing the 21-cent and 5-basis-point standard.

Regulation II is a United States debit-interchange cap. It does not reprice the processor fee file, and it must not be subtracted from fees computed from that file. Do not apply a published Visa or Mastercard United States interchange schedule to GlobalCard, NexPay, SwiftCharge, or TransactPlus. Those names are the schemes in the processor files. Illustrative scheme names in the data dictionary are not a description of this extract.

Sources: 12 CFR 235.3, https://www.federalreserve.gov/frrs/regulations/section-2353-reasonable-and-proportional-interchange-transaction-fees.htm; 12 CFR 235.4, https://www.federalreserve.gov/frrs/regulations/section-2354-fraud-prevention-adjustment.htm; 12 CFR 235.5, https://www.federalreserve.gov/frrs/regulations/section-2355-exemptions.htm; Federal Reserve press release, 25 October 2023, https://www.federalreserve.gov/newsevents/pressreleases/bcreg20231025a.htm.
