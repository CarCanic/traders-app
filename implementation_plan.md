# PIT-8C / PIT-38 Tax Calculator Implementation Plan

A web application to automate Polish tax calculations for capital gains from Trading 212 transactions.

!The most important thing. User wants to type everything by himself.

## Polish Tax Law Context

### PIT-38 (Annual Capital Gains Tax)
- **Who files**: Individual investors with capital gains from securities
- **Tax rate**: 19% flat tax on net capital gains
- **What to report**:
  - Sale proceeds (przychód) from securities
  - Cost basis (koszty uzyskania przychodów) - purchase cost + fees
  - Net gain/loss (dochód/strata)
  - Dividend income (already taxed at source, foreign dividends may need adjustment)

### Exchange Rate Rules (Critical!)
> [!IMPORTANT]
> Per Polish tax law, foreign currency transactions must be converted to PLN using **NBP average exchange rate from the day BEFORE the transaction date** (kurs średni NBP z dnia poprzedzającego dzień transakcji).

This applies to:
- Purchase cost (koszt nabycia)
- Sale proceeds (przychód ze sprzedaży)
- Fees and commissions

---

## NBP API Integration

### API Endpoint
```
https://api.nbp.pl/api/exchangerates/rates/a/{currency}/{date}/?format=json
```

**Table A** = Average exchange rates (kursy średnie) - this is what we need!

### Example Requests
```javascript
// Get USD rate for specific date
fetch('https://api.nbp.pl/api/exchangerates/rates/a/usd/2025-08-18/?format=json')

// Response format:
{
  "table": "A",
  "currency": "dolar amerykański",
  "code": "USD",
  "rates": [
    { "no": "159/A/NBP/2025", "effectiveDate": "2025-08-18", "mid": 3.8542 }
  ]
}
```

### Handling Edge Cases
- **Weekends/Holidays**: NBP doesn't publish rates on non-business days
  - Must fetch the last available rate before the target date
  - API: `https://api.nbp.pl/api/exchangerates/rates/a/{currency}/{startDate}/{endDate}/` 
  - Fetch range and take the last rate before transaction date

---

## Data Flow & Calculations

### Input: Trading 212 CSV Structure
| Column | Description | Tax Relevance |
|--------|-------------|---------------|
| Action | Transaction type | Filter: buy/sell/dividend |
| Time | Transaction timestamp | For NBP rate lookup (day before) |
| ISIN | Security identifier | Position tracking |
| Ticker | Stock symbol | Grouping |
| No. of shares | Quantity | FIFO tracking |
| Price / share | Unit price | Cost/proceeds basis |
| Currency | USD/EUR/GBP | NBP conversion needed |
| Exchange rate | T212's rate | **IGNORE** - use NBP rate |
| Result | T212's P/L | **RECALCULATE** with NBP |
| Total | Transaction total | Verify calculations |
| Withholding tax | Foreign tax paid | For dividend tax credit |
| Currency conversion fee | Fee | Add to cost basis |

### FIFO (First In, First Out) Cost Basis
Per Polish law, when selling securities, cost basis is calculated using FIFO method:
1. Track all purchases per ISIN with: date, quantity, price, NBP rate
2. On sale, match oldest available shares first
3. Handle partial lot sales

### Capital Gains Calculation
```
For each SELL transaction:
  1. Get NBP rate for day before sale date
  2. Sale proceeds (PLN) = shares × price × NBP_rate_sale
  3. Add currency conversion fee to proceeds
  
  4. Match shares using FIFO from purchase history
  5. For each matched purchase lot:
     - Get NBP rate for day before purchase date
     - Cost (PLN) = shares × purchase_price × NBP_rate_buy
     - Add currency conversion fee to cost
  
  6. Gain/Loss = Sale proceeds - Total cost basis
```

### Dividend Calculation
```
For each DIVIDEND:
  1. Get NBP rate for day before dividend date
  2. Gross dividend (PLN) = shares × dividend_per_share × NBP_rate
  3. Withholding tax paid (PLN) = withholding_tax × NBP_rate
  4. Net dividend = Gross - Withholding tax
  
Note: Foreign dividends taxed at source (usually 15-30%)
      May need Form PIT/ZG for foreign tax credit
```

---

## Proposed Changes

### [NEW] Project Structure
```
c:\Users\bialy\Code\projects\trader\
├── index.html              # Main UI
├── styles.css              # Styling
├── package.json            # npm dependencies (Vitest)
├── vitest.config.js        # Test configuration
├── src/
│   ├── main.js             # App entry point
│   ├── csvParser.js        # Trading 212 CSV parsing
│   ├── nbpRates.js         # NBP API integration
│   ├── fifoTracker.js      # FIFO cost basis tracking
│   ├── taxCalculator.js    # PIT-38 calculations
│   └── pdfExport.js        # PDF generation
├── tests/
│   ├── csvParser.test.js   # CSV parsing tests
│   ├── nbpRates.test.js    # NBP rate tests (mocked API)
│   ├── fifoTracker.test.js # FIFO algorithm tests
│   ├── taxCalculator.test.js # Tax calculation tests
│   └── fixtures/           # Test data
│       ├── sample.csv      # Sample Trading 212 export
│       └── nbpRates.json   # Mocked NBP responses
└── lib/
    └── jspdf.min.js        # PDF library (CDN or local)
```

---

### Component: CSV Parser
#### [NEW] [csvParser.js](file:///c:/Users/bialy/Code/projects/trader/js/csvParser.js)
- Parse Trading 212 CSV format
- Convert to structured transaction objects
- Handle date parsing (convert to Date objects)
- Filter by transaction type (buy/sell/dividend)
- Validate required fields

---

### Component: NBP Rate Service
#### [NEW] [nbpRates.js](file:///c:/Users/bialy/Code/projects/trader/js/nbpRates.js)
- Fetch rates from NBP API
- Handle weekends/holidays (find previous business day rate)
- Cache rates to minimize API calls
- Support USD, EUR, GBP currencies

---

### Component: FIFO Tracker
#### [NEW] [fifoTracker.js](file:///c:/Users/bialy/Code/projects/trader/js/fifoTracker.js)
- Track open positions per ISIN
- Purchase lots: `{ date, quantity, pricePerShare, currency, nbpRate, fee }`
- Match sales to oldest purchases
- Handle partial lot consumption
- Return cost basis breakdown for each sale

---

### Component: Tax Calculator
#### [NEW] [taxCalculator.js](file:///c:/Users/bialy/Code/projects/trader/js/taxCalculator.js)
- Process all transactions chronologically
- Calculate per-transaction gain/loss with NBP rates
- Aggregate for PIT-38 summary:
  - Total przychód (proceeds)
  - Total koszty (costs)
  - Net dochód/strata (gain/loss)
  - Podatek 19% (if gain)
- Separate dividend summary

---

### Component: PDF Export
#### [NEW] [pdfExport.js](file:///c:/Users/bialy/Code/projects/trader/js/pdfExport.js)
Using jsPDF library:
- **Summary page**: Totals for PIT-38 fields
- **Detailed pages**: Each transaction with:
  - Date, ticker, action
  - Original amounts + currency
  - NBP rate used (with date)
  - PLN converted amounts
  - FIFO cost basis breakdown
  - Gain/loss

---

### Component: Main UI
#### [NEW] [index.html](file:///c:/Users/bialy/Code/projects/trader/index.html)
- File upload for CSV
- Year selector (for multi-year support later)
- Calculate button
- Results display (summary + table)
- Export to PDF button

#### [NEW] [styles.css](file:///c:/Users/bialy/Code/projects/trader/styles.css)
- Clean, modern design
- Data table styling
- Print-friendly layout

---

## Verification Plan

### Testing Framework: Vitest
We'll use **Vitest** for unit testing - it's fast, works with ES modules, and has a great developer experience.

#### Setup
```bash
npm init -y
npm install -D vitest
```

#### Test Scripts (package.json)
```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

---

### Automated Unit Tests

#### [NEW] [csvParser.test.js](file:///c:/Users/bialy/Code/projects/trader/tests/csvParser.test.js)
| Test Case | Expected Result |
|-----------|----------------|
| Parse valid CSV | All rows parsed to objects |
| Handle quotes in fields | Fields correctly extracted |
| Filter by action type | Only specified types returned |
| Parse dates correctly | Date objects with correct values |
| Handle empty file | Return empty array |
| Handle malformed CSV | Throw descriptive error |

#### [NEW] [nbpRates.test.js](file:///c:/Users/bialy/Code/projects/trader/tests/nbpRates.test.js)
| Test Case | Expected Result |
|-----------|----------------|
| Fetch USD rate for business day | Returns correct rate |
| Fetch EUR rate for business day | Returns correct rate |
| Handle weekend (get Friday rate) | Returns previous Friday's rate |
| Handle holiday | Returns previous business day rate |
| Cache prevents duplicate API calls | Only one fetch per date/currency |
| API error handling | Throws with retry logic |

> [!NOTE]
> NBP API calls will be **mocked** using Vitest's `vi.mock()` to avoid hitting the real API during tests.

#### [NEW] [fifoTracker.test.js](file:///c:/Users/bialy/Code/projects/trader/tests/fifoTracker.test.js)
| Test Case | Expected Result |
|-----------|----------------|
| Single buy, single sell (full) | Cost basis = buy price |
| Multiple buys, single sell (full) | Cost basis from oldest lots |
| Partial sale from one lot | Remaining shares tracked |
| Partial sale across lots | FIFO order maintained |
| Sell more than owned | Throw error |
| Multiple ISINs tracked separately | No cross-contamination |

#### [NEW] [taxCalculator.test.js](file:///c:/Users/bialy/Code/projects/trader/tests/taxCalculator.test.js)
| Test Case | Expected Result |
|-----------|----------------|
| Calculate gain (sell > buy) | Positive result in PLN |
| Calculate loss (sell < buy) | Negative result in PLN |
| Include currency conversion fees | Fees added to cost/subtracted from proceeds |
| Aggregate multiple trades | Correct totals |
| Calculate dividend with withholding | Gross, withholding, net amounts |
| Full year summary | Correct PIT-38 fields |

---

### Integration Tests

#### [NEW] [integration.test.js](file:///c:/Users/bialy/Code/projects/trader/tests/integration.test.js)
- Process real sample CSV (from fixtures)
- Verify FIFO matching works end-to-end
- Check final summary calculations

---

### Manual Verification (Browser)

#### Test: NBP Rate Accuracy
1. Open app, check console for fetched rates
2. Compare with NBP website: https://www.nbp.pl/home.aspx?f=/kursy/kursya.html

#### Test: PDF Export
1. Generate PDF after processing CSV
2. Verify summary totals match UI
3. Verify all transactions listed with correct data

---

## Open Questions for User

1. **Multiple CSV files**: Will you have multiple CSVs for one year, or always one export per year?

2. **Fees handling**: Should currency conversion fees be:
   - Added to cost basis on buys?
   - Deducted from proceeds on sells?
   - Both?

3. **Dividend reporting**: Do you need separate dividend summary for PIT/ZG (foreign income)?

4. **Position carryover**: If you held positions from previous years, how should we handle cost basis for those?
