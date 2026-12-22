
# School Fee Collection and Receipt Manager

## 1. Problem Statement
Schools need an organized system to manage student fee plans, record payments, calculate pending balances and generate payment receipts. Manual record-keeping can lead to mistakes and difficulty tracking payments.

## 2. Proposed Solution
We will develop a Python-based application that manages student fee records, fee plans, simulated payments, outstanding balances and receipts using fictional data.

## 3. Project Goal
To create a simple and reliable School Fee Collection and Receipt Manager using Python and SQLite.

## 4. Target Users
- Admin
- Accountant
- Student/Parent

## 5. Main Features
- Student record management
- Fee plan management
- Simulated payment recording
- Balance calculation
- Receipt generation
- Outstanding fee reports

## 6. Technologies
- Python
- SQLite
- Git
- GitHub
- VS Code

## 7. Project Scope
This project will use fictional student data and simulated payments. It will not process real online payments or connect to banking services.

## 8. Team Members
- Student 1: Parth
- Student 2: Vishal
## 9. Candidate Classes

1. Student – Stores student details.
2. FeePlan – Stores fee structure and payment schedule.
3. Payment – Records student fee payments.
4. Receipt – Generates payment receipts.

## 10. Main Workflow

1. Start the application.
2. Register a student using fictional data.
3. Create and assign a fee plan.
4. Display the total fee amount.
5. Record a simulated payment.
6. Calculate the remaining balance.
7. Generate a payment receipt.
8. Display outstanding fee details.
9. Exit the application.

## 11. Data Fields

### Student
- student_id: Required, Unique
- student_name: Required
- class_name: Required
- fee_plan_id: Required

### FeePlan
- fee_plan_id: Required, Unique
- plan_name: Required
- total_amount: Required
- due_date: Required

### Payment
- payment_id: Required, Unique
- student_id: Required
- amount: Required
- payment_date: Required

### Receipt
- receipt_id: Required, Unique
- payment_id: Required, Unique
- receipt_date: Required
- amount: Required
