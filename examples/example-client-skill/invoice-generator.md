# Example: Invoice Generator (Client-Specific Skill)

> **Complete working example** of client-specific skill

---

## Metadata

```yaml
---
description: "Generate invoice from ACME Corp purchase order PDF"
client: "ACME"
category: "automation"
version: 1.0.0
created: 2026-02-26
---
```

---

## Command Summary

**Name**: `/invoice`

**Purpose**: Automatically generates complete invoice template from ACME Corp purchase order PDF, calculating worked days and formatting output according to ACME requirements.

**When to use**:
- Received monthly purchase order from ACME
- Need to prepare invoice for submission
- Want to avoid manual data entry and calculation errors

**Trigger keywords**: "purchase order", "invoice", "ACME", "fattura"

---

## Usage

**Syntax**:
```
/invoice "[PATH_TO_PDF]"
```

**Examples**:
```
/invoice "C:\Downloads\ACME_PO_12345.pdf"
/invoice "/home/user/documents/acme-order-feb.pdf"
```

**Parameters**:
- `PATH_TO_PDF` (required): Absolute path to ACME purchase order PDF file

---

## What It Does

### Phase 1: Input Validation
- Verify file exists at specified path
- Check file format is PDF
- Validate file size (< 10MB)
- **If validation fails**: Display error with instructions

### Phase 2: Data Extraction
Extract these fields from PDF:
- **Order Number**: Located in top-right corner (format: ACME-XXXXX)
- **Total Amount**: In "Total" row of summary table
- **Order Date**: Below order number
- **Period**: From description field ("Services for [Month] [Year]")

### Phase 3: Data Transformation
Apply business rules:
- **Rule 1**: Calculate days worked = Total Amount ÷ Daily Rate (€250), round DOWN
- **Rule 2**: Validate days between 1-31
- **Rule 3**: Format amounts with 2 decimals, thousand separator

### Phase 4: Output Generation
Generate invoice template:
```
Client: ACME CORP S.R.L.
VAT: IT12345678901
Email: accounting@acmecorp.com
SDI Code: ABCDEFG

Description:
Purchase Order: ACME-[ORDER_NUMBER]
Contract Reference: Agreement 2025-001
Services: Software development and consulting
Period: [MONTH] [YEAR]
Bank: International Bank - IBAN: ITXX...

Quantity: [DAYS] days
Unit Price: €250.00
Subtotal: €[DAYS × 250].00

4% Contribution: €[SUBTOTAL × 0.04]
Stamp Duty: €2.00
Subtotal + Fees: €[TOTAL_WITH_FEES]

VAT 22%: €[TOTAL × 0.22]
Total: €[GRAND_TOTAL]

Payment terms: 30 days from invoice date
```

### Phase 5: Persistence
- Save output to: `output/invoices/invoice_ACME_[DATE].txt`
- Log execution: `client-data/ACME/history.md`

---

## Client-Specific Data

```yaml
client_name: "ACME CORP S.R.L."
client_code: "ACME"
fiscal_data:
  vat_id: "IT12345678901"
  sdi_code: "ABCDEFG"
contact_email: "accounting@acmecorp.com"

templates:
  description: |
    Purchase Order: {ORDER_NUMBER}
    Contract Reference: Agreement 2025-001
    Services: Software development and consulting
    Period: {MONTH} {YEAR}
    Bank: International Bank - IBAN: ITXX1234567890123456789012

  email_subject: "Invoice {INVOICE_NUMBER}/{YEAR} - [Your Name] - {MONTH} {YEAR}"

  email_body: |
    Dear ACME Accounting Team,

    Please find attached invoice {INVOICE_NUMBER}/{YEAR} for services
    rendered during {MONTH} {YEAR} as per purchase order {ORDER_NUMBER}.

    Payment terms: 30 days from invoice date.

    Best regards,
    [Your Name]

calculation_rules:
  daily_rate: 250
  rounding: "DOWN"
  contribution_rate: 0.04
  stamp_duty: 2.00
  vat_rate: 0.22
```

---

## Output Format

```
✅ INVOICE GENERATOR - ACME Corp

📋 Extracted Data:
  - Order Number: ACME-12345
  - Total Amount: €5,432.10
  - Order Date: 2026-02-15
  - Period: February 2026

💼 Calculation:
  - Days worked: 21 (from 5,432.10 ÷ 250 = 21.73, rounded DOWN)
  - Subtotal: €5,250.00 (21 × €250.00)
  - 4% Contribution: €210.00
  - Stamp Duty: €2.00
  - Subtotal + Fees: €5,462.00
  - VAT 22%: €1,201.64
  - Total: €6,663.64

🧾 Invoice Template:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INVOICE TEMPLATE - ACME CORP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Client: ACME CORP S.R.L.
VAT: IT12345678901
Email: accounting@acmecorp.com
SDI Code: ABCDEFG

Description:
Purchase Order: ACME-12345
Contract Reference: Agreement 2025-001
Services: Software development and consulting
Period: February 2026
Bank: International Bank - IBAN: ITXX...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Quantity: 21 days
Unit Price: €250.00
Subtotal: €5,250.00

4% Contribution: €210.00
Stamp Duty: €2.00
Subtotal + Fees: €5,462.00

VAT 22%: €1,201.64
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL: €6,663.64
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Payment terms: 30 days from invoice date

📁 Saved to: output/invoices/invoice_ACME_2026-02-26.txt

✅ Checklist:
  ☑ Order number extracted correctly
  ☑ Days calculated correctly (rounded DOWN)
  ☑ All fees included (4% + €2 stamp)
  ☑ VAT 22% calculated
  ☑ Total matches expected range
```

---

## Business Rules

### Rule 1: Calculate Days Worked
- **Description**: Convert total amount to worked days
- **Formula**: `Days = floor(Total Amount ÷ Daily Rate)`
- **Rounding**: DOWN (floor function)
- **Example**:
  - Input: €5,432.10 ÷ €250 = 21.7284
  - Output: 21 days (not 22)
- **Rationale**: ACME policy - bill only full days completed

### Rule 2: 4% Contribution + Stamp Duty
- **Description**: Add mandatory fees before VAT
- **Formula**: `Fees = (Subtotal × 0.04) + €2.00`
- **Example**:
  - Subtotal: €5,250.00
  - 4% Contribution: €210.00
  - Stamp Duty: €2.00
  - Total Fees: €212.00
- **Rationale**: Required by Italian law for professional services

### Rule 3: VAT Calculation
- **Description**: Apply 22% VAT to subtotal including fees
- **Formula**: `VAT = (Subtotal + Fees) × 0.22`
- **Example**:
  - Base: €5,462.00
  - VAT 22%: €1,201.64
  - Grand Total: €6,663.64
- **Rationale**: Standard Italian VAT rate

---

## Error Handling

### Error 1: File Not Found
```
❌ ERROR: Cannot find file at path

Path: C:\Downloads\ACME_PO_12345.pdf

Solution:
1. Verify file path is correct (use absolute path)
2. Check file exists in specified location
3. Ensure file extension is .pdf (case-insensitive)

Example: /invoice "C:\Users\[user]\Downloads\order.pdf"
```

### Error 2: Cannot Extract Order Number
```
❌ ERROR: Cannot extract Order Number from PDF

This field is required for invoice generation.

Solution:
1. Verify PDF is ACME purchase order (not other document)
2. Check Order Number is visible in PDF (top-right corner)
3. If format changed, contact maintainer for update

Expected format: ACME-XXXXX (e.g., ACME-12345)
```

### Error 3: Invalid Amount Range
```
❌ ERROR: Calculated days outside valid range

Calculated: 0 days
Valid range: 1-31 days

Amount: €125.00
Daily Rate: €250.00
Result: 0.5 → 0 days (rounded down)

Solution:
1. Verify total amount in PDF is correct
2. For partial days, coordinate with ACME on rounding policy
3. Minimum billable: 1 day (€250.00)
```

---

## Testing

### Test Case 1: Standard Monthly Invoice

**Input**: `test-data/acme-order-standard.pdf`

**Expected extraction**:
- Order Number: ACME-67890
- Total: €5,250.00
- Date: 2026-02-20
- Period: February 2026

**Expected calculation**:
- Days: 21 (5,250 ÷ 250 = 21.0 exactly)
- Subtotal: €5,250.00
- 4% + Stamp: €212.00
- Base with fees: €5,462.00
- VAT 22%: €1,201.64
- Total: €6,663.64

**Validation**:
- ☑ Order number correct
- ☑ Days exact (no rounding issue)
- ☑ All fees correct
- ☑ Total matches

---

### Test Case 2: Partial Days (Rounding Test)

**Input**: `test-data/acme-order-partial.pdf`

**Data**:
- Total: €5,432.10

**Expected**:
- Days: 21 (5,432.10 ÷ 250 = 21.7284 → rounded DOWN)
- Subtotal: €5,250.00 (21 × 250)
- Difference: €182.10 (not billed per policy)

**Validation**:
- ☑ Rounding DOWN applied correctly
- ☑ Subtotal uses integer days only

---

### Test Case 3: Missing Field

**Input**: `test-data/acme-order-incomplete.pdf` (missing Order Number)

**Expected behavior**: Error message

**Expected output**:
```
❌ ERROR: Cannot extract Order Number from PDF
[... error message as documented above ...]
```

**Validation**:
- ☑ Error caught before calculation
- ☑ Helpful error message
- ☑ No partial output generated

---

## Integration

### Typical Workflow

```
1. Receive email: "ACME purchase order attached"
   ↓
2. Save PDF to Downloads
   ↓
3. User: "generate invoice for ACME"
   ↓
4. Claude suggests: "/invoice"
   ↓
5. User: /invoice "C:\Downloads\ACME_PO_12345.pdf"
   ↓
6. Output displayed + saved
   ↓
7. User reviews and submits to ACME
```

### Related Commands

- `/quickverify` - Verify calculations manually if needed
- `/email-template` - Generate email body (if separate command exists)

---

## Maintenance Log

### Version History

```
v1.0.0 (2026-02-26): Initial release
  - Extract: Order Number, Amount, Date, Period
  - Calculate: Days, Fees, VAT
  - Output: Complete invoice template
```

### Known Issues

None currently.

### Future Enhancements

- [ ] Support ACME format v2.0 (when released)
- [ ] Auto-send email (requires email integration)
- [ ] Generate PDF invoice (requires PDF library)

---

## Files

**This example includes**:
- This documentation: `invoice-generator.md`
- Test data: `test-data/` (3 sample PDFs)
- Output examples: `output-examples/` (3 generated invoices)

**To use as template**:
1. Copy this file to `.claude/commands/invoice.md`
2. Replace ACME data with your client data
3. Adjust business rules as needed
4. Test with real purchase orders
5. Deploy

---

**Example Version**: 1.0.0
**Template Used**: `client-specific-skill.md`
**Time to Create**: ~45 minutes
**Last Updated**: 2026-02-26
