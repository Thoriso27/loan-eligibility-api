# Loan Eligibility API (Go)

This project implements a Loan Eligibility API in Go. It checks loan eligibility based on salary and credit information by calling two services:

- Salary Verification API (`POST /verify-salary`, port 8081)
- Credit Bureau API (`POST /check-credit`, port 8082)

The Salary Verification and Credit Bureau services are embedded as mock endpoints inside the main service, making it fully self-contained and deployable.

## Decision Rules

- Monthly salary ≥ 3 × monthly repayment
- Credit score ≥ 600
- No active defaults
- ≤ 3 active loans

Monthly repayment uses an amortized payment formula. Configure the annual interest rate via `ANNUAL_INTEREST_PERCENT`.

## Project Structure

- Main service: Loan Eligibility API with embedded salary and credit mocks
- `salary-api/`: original Salary Verification microservice
- `credit-api/`: original Credit Bureau microservice

## Endpoints

### 1. Apply for Loan

- **URL:** `/apply-loan`
- **Method:** `POST`
- **Request Body:**

```json
{
  "national_id": "12345678",
  "loan_amount": 50000,
  "term_months": 12
}
```

## Test Data

### Salary Data

- `12345678`: monthly salary 350,000
- `87654321`: monthly salary 120,000
- `99999999`: monthly salary 500,000

### Credit Data

- `12345678`: credit score 650, 0 active defaults, 2 active loans
- `87654321`: credit score 540, 0 active defaults, 1 active loan
- `99999999`: credit score 720, 1 active default, 4 active loans

## Error Handling and Business Logic

- **Embedded Salary and Credit Mocks**
  - For deployment, the salary (`/verify-salary`) and credit (`/check-credit`) services are included as internal mocks.
  - If a `national_id` is not found, the loan is declined with a clear reason.
  - Internal errors are handled gracefully with appropriate HTTP status codes.

- **Original Services**
  - The `salary-api` and `credit-api` folders contain the full original microservices.
  - They include full error handling and retry logic for real external service calls.
  - They are included for reference and show how the microservices would work in a production environment.

## Mathematical Approach

### Monthly Repayment (Amortized Payment Formula)

For a loan amount **P**, repaid in **n** equal monthly payments with monthly interest rate **r**, the monthly repayment **M** is:

```
M = P × r × (1 + r)^n / ((1 + r)^n − 1)
```

- `P` — loan amount (`loan_amount`)
- `n` — number of months (`term_months`)
- `r` — monthly interest rate = `ANNUAL_INTEREST_PERCENT / 100 / 12`

**Derivation.** A payment made in month *k* is worth `M / (1 + r)^k` today. The loan is fully repaid when the present value of all payments equals the amount borrowed:

```
P = M/(1+r) + M/(1+r)^2 + … + M/(1+r)^n
```

This is a geometric series. Summing it and solving for `M` gives the formula above.

**Zero interest.** When `r = 0` the formula divides by zero, so the repayment is simply `M = P / n`.

### Affordability Rule

The rule `salary ≥ 3 × M` means the monthly repayment may be at most one third (about 33%) of monthly salary. This is a debt-to-income limit that leaves the applicant enough income for living costs.

Rearranging the formula gives the maximum loan an applicant can afford for a given salary and term:

```
P_max = (salary / 3) × (1 − (1 + r)^(−n)) / r
```

### Worked Example

Assuming `ANNUAL_INTEREST_PERCENT = 24` (so `r = 0.02`), applicant `12345678` requests 50,000 over 12 months:

- `(1.02)^12 ≈ 1.2682`
- `M = 50,000 × 0.02 × 1.2682 / 0.2682 ≈ 4,728` per month

- Salary ≥ 3 × M: 350,000 ≥ 14,184 (pass)
- Credit score ≥ 600: 650 (pass)
- No active defaults: 0 (pass)
- ≤ 3 active loans: 2 (pass)

**Decision: approved.**

The other test applicants are declined:

- `87654321`: credit score 540 is below 600.
- `99999999`: has 1 active default and 4 active loans.

At the same rate, applicant `87654321` (salary 120,000) could afford up to about 423,000 over 12 months on salary alone, but is declined on credit score.
