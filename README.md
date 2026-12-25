
# CIN & LLPIN Validator

A web-based dashboard for bulk validation and decoding of Indian Corporate Identification Numbers (CIN) and Limited Liability Partnership Identification Numbers (LLPIN).

## Live Demo

https://cin-llpin-validator.vercel.app/

## Features

- Bulk CIN and LLPIN input.
- Structural format validation.
- Field-level validation errors.
- CIN details decoding, including listing status, industry code, state, incorporation year, and company category.
- Separate Companies and LLPs views.
- Validation history and reports.
- Search and filtering.
- CSV export.
- Responsive dashboard interface.
## 📸 Project Screenshots

### 1. Company Details
![Companies](./Campanies.png)

### 2. Dashboard Overview
![Dashboard Overview](./DashBoard%20Overview.png)

### 3. LLP Records
![LLPs](./LLP'S.png)

### 4. Reports
![Reports](./Reports.png)

### 5. Validation Results
![Validation Results](./validation%20results.png)

## CIN Format

A CIN contains 21 characters:

| Position | Description |
|---|---|
| 1 | Listing status (L/U) |
| 2–6 | Industry code |
| 7–8 | State code |
| 9–12 | Incorporation year |
| 13–15 | Company category |
| 16–21 | ROC registration number |

## LLPIN Format

An LLPIN follows a format consisting of three letters and four digits, with an optional hyphen separator.

## Technology Stack

- HTML
- CSS
- JavaScript
- Vercel
- GitHub

## Run Locally

1. Clone this repository:

   ```bash
   git clone https://github.com/rohithreddybaddam2-arch/cin-llpin-validator.git
   ```

2. Open the project folder.
3. Open `index.html` in your browser or use VS Code Live Server.

## Important Disclaimer

This application performs structural format validation and decoding only. It does not connect to the Ministry of Corporate Affairs (MCA) database and does not verify the actual registration status or authenticity of company records.

## Deployment

Deployed using Vercel.

## Author

Developed as a web-based CIN and LLPIN validation project.

