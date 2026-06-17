# PM-04-PS04 — Municipal Billing Automation

> A UiPath RPA automation project for processing municipal billing data, extracting tender email notices from PDFs, calculating VAT, identifying peak usage periods, and generating billing summary reports.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Workflows](#workflows)
- [Data Files](#data-files)
- [Dependencies](#dependencies)
- [Variables](#variables)
- [How to Run](#how-to-run)
- [Output](#output)
- [Author](#author)

---

## Overview

**Project Name:** PM-04-PS04  
**Description:** Billing  
**Type:** Unattended Process  
**Framework:** Windows  
**Studio Version:** 26.0.191.0  
**Project Version:** 1.0.0  
**Expression Language:** Visual Basic  

This automation reads municipal billing data from a CSV file, cleans and processes the data, calculates VAT, identifies peak electricity usage months, extracts tender notice information from a PDF, and compiles the results into a summary report.

---

## Project Structure

```
PM04_PS04/
├── Main.xaml                          # Entry point workflow
├── project.json                       # UiPath project configuration
├── Workflows/
│   ├── CalculateVAT.xaml              # Calculates VAT on billing amounts
│   ├── CleanData.xaml                 # Cleans and normalises raw CSV data
│   ├── ExtractTenderEmails.xaml       # Extracts email addresses from tender PDF
│   ├── FindPeakUsage.xaml             # Identifies peak electricity usage month
│   ├── GenerateReport.xaml            # Generates billing summary report
│   └── ReadCSVData.xaml               # Reads and loads the CSV billing data
├── Data/
│   ├── Input/
│   │   ├── municipal_billing.csv      # Raw municipal billing input data
│   │   └── tender_notices.pdf         # Tender notices PDF (source of emails)
│   └── Output/
│       ├── Billing_Summary.csv        # Generated billing summary
│       └── Report_Notes.txt           # Key report metrics (peak month, averages)
```

---

## Workflows

| Workflow | Description |
|---|---|
| `Main.xaml` | Orchestrates all sub-workflows in sequence |
| `ReadCSVData.xaml` | Reads `municipal_billing.csv` into a DataTable |
| `CleanData.xaml` | Removes invalid/empty rows and normalises data |
| `CalculateVAT.xaml` | Applies VAT calculations to billing amounts |
| `FindPeakUsage.xaml` | Determines the month with the highest electricity usage and calculates the average |
| `ExtractTenderEmails.xaml` | Uses PDF/OCR activities to extract email addresses from `tender_notices.pdf` |
| `GenerateReport.xaml` | Writes the processed data to `Billing_Summary.csv` and `Report_Notes.txt` |

---

## Data Files

### Input

| File | Description |
|---|---|
| `Data/Input/municipal_billing.csv` | Raw municipal billing records |
| `Data/Input/tender_notices.pdf` | Tender notices document containing email addresses |

### Output

| File | Description |
|---|---|
| `Data/Output/Billing_Summary.csv` | Processed and cleaned billing summary |
| `Data/Output/Report_Notes.txt` | Key metrics e.g. Peak Usage Month, Average Electricity Usage |

---

## Dependencies

| Package | Version |
|---|---|
| `UiPath.System.Activities` | 26.2.4 |
| `UiPath.Excel.Activities` | 3.5.0-preview |
| `UiPath.PDF.Activities` | 4.1.0-preview |
| `UiPath.OCR.Activities` | 4.1.0-preview |
| `UiPath.DocumentUnderstanding.Activities` | 3.0.0-preview |
| `UiPath.IntegrationService.Activities` | 1.24.0 |

---

## Variables

The following variables are used in `Main.xaml`:

| Variable | Type | Description |
|---|---|---|
| `strCSVPath` | String | File path to the input CSV file |
| `strPdfPath` | String | File path to the tender notices PDF |
| `strOutputPath` | String | Directory path for output files |
| `dtBilling` | DataTable | Holds the loaded and cleaned billing data |
| `listEmails` | List\<String\> | List of email addresses extracted from the PDF |
| `strPeakMonth` | String | The month with the highest electricity usage |
| `dblAvgElectricity` | Double | Average electricity usage across all months |

---

## How to Run

1. Open the project in **UiPath Studio**.
2. Ensure all dependencies are installed (check `project.json` or use the **Manage Packages** panel).
3. Verify the input files exist at:
   - `Data/Input/municipal_billing.csv`
   - `Data/Input/tender_notices.pdf`
4. Press **Run** (`F5`) or click the **Run** button in the Studio toolbar.
5. The robot will execute `Main.xaml` which calls all sub-workflows automatically.

---

## Output

After a successful run, the following files will be updated in `Data/Output/`:

- **`Billing_Summary.csv`** — Full processed billing data with VAT applied.
- **`Report_Notes.txt`** — Contains metrics such as:
  - Peak Usage Month
  - Average Electricity Usage (units)

**Example Report Notes:**
```
Peak Usage Month: Feb-2025
Average Electricity Usage: 453.33 units
```

---

## Author

**Shanon Lutchman**  
📧 shanonlutchman@gmail.com  


---

*Generated for UiPath RPA project PM-04-PS04*
