---
name: eu-einvoicing
description: Build, validate, auto-fix, and export compliant European EN 16931 electronic invoices (German XRechnung 3.0, French Factur-X 1.07 ISO 19005-3 PDF/A-3b, Belgian Peppol BIS 3.0, Polish KSeF FA(3)), verify 9-country EU VAT and Peppol EAS check digits offline, and map invoices to DATEV EXTF and French FEC accounting ledgers.
---

# European EN 16931 E-Invoicing & PDF/A-3b Compliance

Use this skill whenever generating, debugging, validating, or exporting European structured B2B/B2G electronic invoices (`EN 16931`, `XRechnung 3.0`, `Factur-X 1.07`, `ZUGFeRD 2.4`, `Peppol BIS Billing 3.0`, `KSeF FA(3)`, `FatturaPA 1.2.2`, `Facturae 3.2.2`).

## Examples
- Generate a KoSIT-compliant German XRechnung 3.0 UBL 2.1 XML invoice with BuyerReference `04011000-1234512345-06` and verify `BR-CO-10..16` exact-cent VAT math
- Verify 9-country European VAT and Peppol EAS check digits offline (`BE 0208` without `"BE"` prefix, `FR SIRET/TVA`, `DE USt-IdNr.`, `PL NIP`, `IT Partita IVA`, `ES NIF/CIF`, `NL BTW/KvK`, `AT UID`, `CH UID`)
- Convert batches of e-invoice XMLs into German DATEV `EXTF` v700 `Buchungsstapel` (`SKR03`/`SKR04`) or balanced 18-column French DGFiP `FEC` files

## Guidelines
- Compute `BT-117` category VAT at the `(CategoryCode, Rate)` group level (`BG-23`): `round2(BT-116 * BT-119 / 100)`, never by summing rounded line-level VAT
- In UN/CEFACT CII, `<ram:TaxTotalAmount currencyID="EUR">` must carry `@currencyID`, whereas sibling monetary totals omit `@currencyID`
- In Belgian Peppol (`schemeID="0208"`), `<cbc:EndpointID>` holds the 10-digit KBO/BCE number without `"BE"`, while `BT-31` `<cbc:CompanyID>` retains `"BE0403170701"`
- Never emit empty XML tags (`<cbc:Note/>`) in Peppol UBL (`PEPPOL-EN16931-R008`)
- Upstream repository & zero-upload test studio: https://github.com/francis-lhj1994/eu-einvoice-skill and https://levelpdf.com
