# Debt Transparency PH — Project Plan

## 1. Project Overview

**Debt Transparency PH** is a financial transparency and education platform designed to help Filipinos understand loans, interest rates, mortgages, and debt obligations.

The platform will allow users to:

- Calculate loan payments accurately
- Compare loan products from Philippine banks
- Understand the real cost of borrowing
- Learn financial concepts related to debt
- Avoid high-interest and predatory loans

The platform aims to improve **financial literacy and transparency** in lending.

---

# 2. Project Goals

## Primary Goals

- Educate Filipinos about loans and debt
- Provide accurate loan calculators
- Offer transparent comparisons of bank loan products
- Help users understand the real cost of borrowing

## Secondary Goals

- Promote financial literacy
- Reduce predatory lending risks
- Provide open financial data tools

---

# 3. Target Users

## Primary Users

- Young professionals applying for loans
- First-time home buyers
- Credit card users
- OFWs planning housing loans
- Small business owners

## Secondary Users

- Students learning about finance
- Financial educators
- Researchers and journalists

---

# 4. Core Features

## 4.1 Loan Calculator

A universal calculator for personal loans.

### Inputs

- Loan amount
- Interest rate
- Loan term (months/years)

### Outputs

- Monthly payment
- Total interest paid
- Total repayment amount

### Additional Features

- Interactive payment chart
- Amortization table

---

## 4.2 Mortgage Calculator

For housing loans and real estate financing.

### Inputs

- Property price
- Downpayment
- Interest rate
- Loan term

### Outputs

- Monthly mortgage payment
- Total loan interest
- Total cost of property

---

## 4.3 Bank Loan Comparison

Compare loan offers from Philippine banks.

### Example Banks

- Bank of the Philippine Islands
- BDO Unibank
- Metropolitan Bank & Trust Company
- Security Bank Corporation
- Land Bank of the Philippines

### Features

- Interest rate comparison
- Monthly payment comparison
- Total repayment comparison
- Filter by loan type
- Sort by cheapest loan

---

## 4.4 Credit Card Debt Calculator

Helps users understand credit card interest.

### Inputs

- Credit card balance
- Monthly payment
- Interest rate

### Outputs

- Months needed to pay off debt
- Total interest paid
- Payment schedule

---

## 4.5 Debt Health Calculator

Evaluate financial health.

### Inputs

- Monthly income
- Monthly debt payments

### Output

Debt-to-Income Ratio and risk level.

| Ratio | Meaning |
|------|------|
| <30% | Healthy |
| 30–40% | Risk |
| >40% | Dangerous |

---

## 4.6 Loan Trap Simulator

Educational tool demonstrating how high-interest loans grow over time.

### Example Scenarios

- Payday loans
- Online lending apps
- Microfinance loans

### Output

Graph showing debt growth.

---

## 4.7 Pag-IBIG Housing Loan Calculator

Many Filipinos rely on the government housing program.

### Features

- Pag-IBIG loan limits
- Monthly amortization
- Affordable house price estimator

---

## 4.8 Financial Education Section

Educational content explaining financial concepts.

Topics include:

- What is interest?
- Fixed vs variable interest rates
- Loan amortization
- Credit card debt traps
- Responsible borrowing

Content should be available in **English and Filipino**.

---

# 5. Bank Data Integration

To provide real-time or updated loan information, the platform will integrate bank data using multiple methods.

## Integration Methods

### Bank APIs

If available, fetch loan rates directly from bank APIs.

### Financial Aggregators

Possible integrations with financial data providers such as:

- Plaid
- Salt Edge
- Tink

### Public Data Scraping

Extract publicly available loan rates from bank websites.

### Manual Data Sources

Initially maintain a verified dataset of loan rates.

---

# 6. System Architecture

## Frontend

- React
- Tailwind CSS
- Chart.js / Recharts

Frontend responsibilities:

- User interface
- Calculator logic
- Charts and visualizations

---

## Backend

A backend service will manage bank rate data.

Possible stack:

- Node.js
- Express or Fastify

Responsibilities:

- Fetch bank data
- Normalize interest rates
- Provide API endpoints
- Store loan product information

---

## Database

Possible databases:

- PostgreSQL
- MongoDB

Stored data includes:

- Bank loan products
- Interest rates
- Loan terms
- Fees and conditions

---

## Hosting

Frontend hosting:

- GitHub Pages
- Cloudflare CDN

Backend hosting:

- Cloud server
- Serverless platform

---

# 7. Data Update System

A scheduled system will update bank rates regularly.

### Process

1. Scheduler runs periodically
2. Fetch data from bank sources
3. Normalize data formats
4. Store updated data
5. Serve via API

Update frequency may be daily or weekly.

---

# 8. API Design

Example API endpoints:
