# IBM Mainframe Payroll System — TN3270


A payroll processing program written in IBM/370 Assembly Language, assembled and executed on a mainframe system using the ASSIST assembler. The program reads employee records, stores them in a structured in-memory table, performs payroll calculations using packed decimal arithmetic, and generates a formatted multi-page payroll report.

---

## Overview

This program processes payroll for up to 120 employees. It reads raw employee data from an input file, organizes it into a table, then calculates gross pay, federal and state tax withholdings, and net pay for each employee. It outputs a formatted report complete with column headers, paginated employee detail lines, and a summary totals page.

The program is structured across five separate **CSECTs** (control sections)

---

## Program Structure

### `PAYROLL` — Main Control CSECT
The entry point of the program. Sets up base registers across a 3×4096 byte addressability range, establishes the register save area linkage, then calls `BUILDTBL` and `PROCTBL` in sequence before exiting cleanly with a return code of 0.

### `BUILDTBL` — Table Builder CSECT
Reads the input data file record by record. The first record contains the federal and state tax rates, which are packed and passed to subsequent routines. All remaining records contain employee data (ID, hourly pay, hours worked, deductions, and bonus), which are packed and stored sequentially into the `EMPTBL` table — a block of storage sized for 120 entries of 42 bytes each using a DSECT (`$TEMPENT`) for addressability.

### `PROCTBL` — Table Processor & Report Generator CSECT
Iterates through every entry in the employee table. For each employee it:
- Unpacks and formats the employee ID and name
- Calculates gross pay: `(hourly rate × hours worked) + bonus − deductions`
- Calls `CALCNPAY` to compute federal withholding, state withholding, and net pay
- Formats all monetary values using `EDMK` with floating dollar sign insertion
- Prints a formatted detail line via `XPRNT`
- Accumulates running totals for gross pay, federal withholding, state withholding, and net pay
- Handles automatic page breaks every 19 employees with re-printed column headers

After the loop, calls `CALCAVG` for each total to compute averages, then prints the final summary page.

### `CALCNPAY` — Net Pay Calculator CSECT
A reusable subroutine that receives pointers to gross pay, tax rate percentages, and output fields via a parameter list. Computes:
- **Federal withholding**: `gross × federal rate`, shifted and rounded
- **State withholding**: `gross × state rate`, shifted and rounded
- **Net pay**: `gross − federal withholding − state withholding`

Results are written back through the passed pointers.

### `CALCAVG` — Average Calculator CSECT
Receives a total, an employee count, and an output field. Divides using `DP`, adjusts the decimal, and performs banker's-style rounding by inspecting the first dropped digit before writing the result.

---

## Sample Output

```
                    CHICAGO SOFTWARE COMPANY, INC.                   PAGE:    1
                       EMPLOYEE PAYROLL REPORT
EMPLOYEE   EMPLOYEE                     HOURLY      HOURS            EMPLOYEE     EMPLOYEE FEDERAL    EMPLOYEE STATE        EMPLOYEE
ID         NAME                            PAY     WORKED           GROSS PAY          WITHHOLDING       WITHHOLDING         NET PAY
---------  -------------------------   --------   --------    ---------------     ----------------    --------------   -------------

52-345245  JOAN TOWER                   $15.25      80.50            $1,722.75             $133.51             $55.99      $1,533.25
03-456322  WOLFGANG AMADEUS MOZART      $19.00      80.75            $1,547.69             $119.95             $50.30      $1,377.44
...

       NUMBER OF EMPLOYEES:            117
           TOTAL GROSS PAY:         $330,791.71              AVERAGE GROSS PAY:        $2,827.28
 TOTAL FEDERAL WITHHOLDING:          $25,636.25    AVERAGE FEDERAL WITHHOLDING:          $219.11
   TOTAL STATE WITHHOLDING:          $10,750.66      AVERAGE STATE WITHHOLDING:           $91.89
             TOTAL NET PAY:         $294,404.80                AVERAGE NET PAY:        $2,516.28
```

---

## Files

| File | Description |
|---|---|
| `ABRAR_ASSEMBLER.asm` | Complete IBM/370 assembly source |

---

*Assembled and executed with zero errors and zero warnings on NIU's mainframe system — May 5, 2025.*
