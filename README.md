# phython
Invoice Processing System (Simulated)

Project Overview

This project is a simulated invoice processing system developed using Python and FastAPI. It accepts invoice data, validates invoice details, calculates invoice totals, detects duplicate invoices, and generates reports through REST APIs.

Objectives

- Build an invoice processing API.
- Validate invoice information.
- Detect duplicate invoices.
- Calculate invoice totals.
- Generate reporting outputs.
- Demonstrate API validation and testing.

Technologies Used

- Python
- FastAPI
- Pydantic
- Pytest
- REST API
- JSON

Project Features

1. Create and process invoices.
2. Validate invoice dates and amounts.
3. Detect duplicate invoices.
4. Calculate invoice totals.
5. Generate invoice summary reports.
6. Filter invoices by supplier and status.

API Endpoints

Method| Endpoint| Purpose
GET| "/"| Check API status
POST| "/invoices"| Create invoice
GET| "/reports/summary"| Generate summary
GET| "/reports/invoices"| View invoices

Installation and Setup

git clone YOUR_GITHUB_REPOSITORY_LINK
cd invoice-processing

pip install -r requirements.txt

uvicorn main:app --reload

Open the API documentation:

"http://127.0.0.1:8000/docs"

Testing

Run automated tests:

pytest -q

Sample Invoice Data

{
  "supplier_id": "SUP-001",
  "invoice_number": "INV-1001",
  "invoice_date": "2026-12-01",
  "due_date": "2026-12-31",
  "currency": "INR",
  "lines": [
    {
      "description": "Electronic Components",
      "quantity": 2,
      "unit_price": 1250
    }
  ]
}

Assumptions and Decisions

- Synthetic invoice data is used.
- Duplicate invoices are identified using supplier ID and invoice number.
- Due date cannot be earlier than invoice date.
- Invoice totals are calculated from quantity and unit price.
- Data is stored temporarily in memory.

Limitations

- No permanent database storage.
- No OCR or PDF invoice extraction.
- No currency conversion.
- No production authentication.

Project Deliverables

- Working invoice processing API.
- Reporting API.
- Invoice validation.
- Automated test cases.
- Documentation of assumptions and limitations.

Author

Your Name: Madhulak Gurjar 

Course: B.Tech

Department: Electronics

Conclusion

This project demonstrates a basic invoice processing workflow using Python and FastAPI, including invoice validation, duplicate detection, total calculation, reporting, and testing.
my project
Parse Invoice CSV

Project Overview

This project is part of an Invoice Processing (Simulated) task. The main objective is to read, parse, validate, and process invoice data from a CSV file using Python.

The project demonstrates basic data processing, CSV handling, data validation, and error checking.

Objectives

- Read invoice data from a CSV file.
- Parse and organize invoice records.
- Identify missing or invalid values.
- Check duplicate invoice records.
- Validate invoice amounts and dates.
- Generate a processed output CSV file.

Technologies Used

- Python
- Pandas
- CSV
- Visual Studio Code
- GitHub

Project Structure

Parse-Invoice-CSV/
│
├── invoices.csv
├── main.py
├── cleaned_invoices.csv
├── README.md
├── assumptions.md
└── screenshots/

How to Run the Project

Step 1: Clone the repository.

git clone YOUR_GITHUB_REPOSITORY_LINK

Step 2: Open the project folder.

cd Parse-Invoice-CSV

Step 3: Install the required library.

pip install pandas

Step 4: Run the Python program.

python main.py

Validation

The project is intended to check:

- Missing values
- Duplicate invoice IDs
- Invalid invoice amounts
- Date format issues
- Invoice total calculations

Assumptions and Decisions

- The supplied CSV file is used as the input source.
- Invoice records are processed according to the available columns.
- Missing or invalid data is identified during validation.
- Original input data is preserved.
- Any processing limitations are documented.

Expected Output

The program generates a processed invoice CSV file containing the validated invoice records.

Evidence

Screenshots of code execution, validation results, and generated output will be included in the "screenshots" folder.

Limitations

- The project uses simulated invoice data.
- It does not connect to a real accounting system.
- Validation depends on the columns and formats available in the supplied CSV file.

Author

B.Tech Electronics Engineering Student

Project Type

Python | CSV Processing | Data Validation

---

Note: This project is developed for educational and practical learning purposes.
