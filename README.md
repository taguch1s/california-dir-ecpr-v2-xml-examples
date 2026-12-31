# California DIR eCPR V2 XML examples and templates

Complete sample files for the California Department of Industrial Relations (DIR) electronic certified payroll report (eCPR), in the **V2** XML format. Every person, company, address and number in this repository is made up.

DIR supports the old **V1** format (`CPR.xsd`) only until **January 13, 2027** ([DIR V2 FAQ, PDF](https://www.dir.ca.gov/Public-Works/CPR/eCPR-XML-Submission-V2-FAQ.pdf)). After that, XML uploads must follow [`eCPR-v2.xsd`](https://www.dir.ca.gov/Public-Works/CPR/eCPR-v2.xsd).

## What's here

| File | Shows |
| --- | --- |
| [`examples/01-basic-single-worker.xml`](examples/01-basic-single-worker.xml) | One journeyman, one classification, 40 straight-time hours and 2 overtime hours |
| [`examples/02-multi-classification-worker.xml`](examples/02-multi-classification-worker.xml) | One employee in two classifications, including a day split 4 + 4 hours |
| [`examples/03-apprentice-worker.xml`](examples/03-apprentice-worker.xml) | An apprentice, with `apprenticeLevel` filled in |
| [`examples/04-statement-of-non-performance.xml`](examples/04-statement-of-non-performance.xml) | A week with no work (`statementOfNP` is `true`) |
| [`templates/`](templates) | Three CSV sheets with made-up rows: employee roster, weekly hours, weekly pay |

The four XML files pass the official `eCPR-v2.xsd`, plus extra checks on dates, hours, rates and totals, with 0 errors and 0 warnings. That doesn't mean DIR has reviewed them.

**Don't upload these files.** The PWCR number (`0000000000`), project ID (`000000`) and SSNs (`000000001` and so on) are placeholders. The wage, fringe and tax amounts are also invented, so don't use them as prevailing wage rates or withholding figures.

## V1 to V2: what changed

### Namespace and version

```xml
<!-- V1 -->
<eCPR xmlns="http://www.dir.ca.gov/dlse/CPR-Prod-Test/CPR.xsd">

<!-- V2 -->
<eCPR xmlns="https://www.dir.ca.gov/Public-Works/CPR/eCPR-v2.xsd">
  <version>2.0</version>
```

You can use the default namespace, as above, or a prefix, as the files in `examples/` do (`CPR:eCPR`). With a prefix, every element needs it.

### 17 elements removed

Delete these. V2 has no replacement for them, and leaving one in fails validation.

| V1 block | Removed elements |
| --- | --- |
| `contractorInfo` (7) | `contractorLicense`, `licenseType`, `licenseNum`, `contractorFEIN`, `contractorAddress`, `insuranceNum`, `contractorEmail` |
| `projectInfo` (9) | `contractAgencyID`, `contractAgency`, `projectName`, `awardingBodyID`, `projectNum`, `contractID`, `projectLocation`, `description`, `county` |
| `employee` (1) | `numWithholdingExemp` |

### 8 elements restructured

| V1 | V2 |
| --- | --- |
| `name` | `firstName`, `lastName`, `middleName`, in that order |
| `workClass` | `classifications/classification` with a `name` attribute, `craft`, `employeeLevel` and `apprenticeLevel` |
| `payroll` | No such block. Its contents move to `classification`, `payments`, `deductions` and `earnings` |
| `grossAmountEarned` | `earnings` |
| `thisProject` | `earnings/grossThisProject` |
| `allWork` | `earnings/grossAllWork` |
| `deductionsContribPay` | `fringe` and `fringePaid` for each classification, plus `payments` and `deductions` for the employee |
| `total` | `deductions/totalDeductions` |

### Element order

V2 fails a file whose elements are out of order.

- **`employee`:** `firstName`, `lastName`, `middleName`, `address`, `ssn`, `itin`, `notes`, `classifications`, `payments`, `deductions`, `earnings`
- **`classification`:** `craft`, `employeeLevel`, `apprenticeLevel`, `hrsWorkedEachDay`, `fringePaid`, `fringe`, `totHrs`, `hrlyPayRate`

A comment at the top of `eCPR-v2.xsd` also lists `classificationOther`, `craftOther` and `totalFringeRate`. The schema doesn't define them, so a file that includes them fails.

## Common errors and fixes

### The schema rejects the file

| Field | Problem | Fix |
| --- | --- | --- |
| `contractorPWCR` | `NA`, dashes, or a missing digit | Exactly 10 digits. V2 no longer accepts `NA` |
| `ssn`, `itin` | `000-00-0001`, or a leading zero lost in Excel | Exactly 9 digits with no dashes: `000000001`. Leave the unused one empty |
| `zip` | `7001` instead of `07001` | `12345` or `12345-6789`. Format the Excel column as Text |
| `statementOfNP`, `paidToEmployee`, `paidToBenefitPlan` | `True`, `FALSE`, `1` | Lowercase `true` or `false` |
| `classification` | No `name` attribute (DIR also rejects an empty one) | Fill in `name` on every classification, as it appears in your payroll records. DIR changes a name it doesn't recognize to "Other" |
| `employeeLevel` | `Journeyman` | Lowercase `journeyman` or `apprentice` |
| Money and hours | `$1,200.00`, `(50.00)`, or an empty value | Plain numbers with up to 2 decimals. Use `0.00` for none |
| `hrsWorkedEachDay` | Fewer or more than 7 `day` elements | Always include 7, even for days with no work |

### The schema passes, but the file breaks another rule or the numbers are wrong

The schema doesn't check any of these. DIR's [FAQ](https://www.dir.ca.gov/Public-Works/CPR/eCPR-XML-Submission-V2-FAQ.pdf) says a file can pass validation even when its totals don't add up.

| Field | Check |
| --- | --- |
| `totalHrlyPayRateStraightTime`, `...Overtime`, `...Doubletime` | Base rate plus all fringe amounts. DIR stores your number and doesn't recalculate it |
| `totHrs` | Each total equals the sum of its 7 daily values, and a classification has more than 0 hours |
| `day` | `id` runs from 1 to 7, and the dates are the 7 days ending on `forWeekEnding` |
| Hours in one day | No more than 24 for one employee, across all classifications |
| `fringePaid` | At least one of the two fields is `true` |
| `apprenticeLevel` | 1 to 10 for an apprentice, empty for a journeyman |
| `totalDeductions` | The sum of the deduction fields. `travelSubs` isn't a deduction |
| `grossThisProject` | No more than `grossAllWork` |
| `ssn` | One `employee` per SSN. DIR rejects both if there are two, so put all of a person's classifications under one `employee` |
| `notes` and other text | No line breaks or tabs |
| `payrollNum`, `amendmentNum` | Leave empty or omit. DIR assigns them |
| No-work week | Set `statementOfNP` to `true`. DIR then ignores any employees in the file |

## CSV templates

The three sheets split a week of payroll into parts that are easy to fill in from a payroll report:

1. [`1-employees-roster.csv`](templates/1-employees-roster.csv): names, SSNs or ITINs, and addresses. Reuse it every week.
2. [`2-weekly-hours.csv`](templates/2-weekly-hours.csv): one row per employee, day and classification.
3. [`3-weekly-pay.csv`](templates/3-weekly-pay.csv): gross, deductions, net pay and check number.

Prefer Google Sheets? [Make a copy of the combined 3-sheet Google Sheets template](https://docs.google.com/spreadsheets/d/1_Cwp25ADJ1Nz5j8aaogRF9ZcDZoTuvxn6WrSgkrVXIc/copy) (includes a guide tab and the three sheets), then export each sheet as CSV.

DIR's portal doesn't accept these CSV files. It takes manual entry or XML. The sheets are the input format for Local eCPR (below), where you also enter the craft, level, rates and fringe for each classification label, such as `Electrician APP5`. You can also use them as a layout for your own script.

The rows aren't the source of every XML example. Only Demo Alpha appears in both.

## Check your own file without uploading it

A real eCPR file holds names, home addresses, SSNs and wages. Don't paste one into an online XML validator, and never commit one to a public repository or attach it to an issue here.

[Local eCPR](https://local-ecpr.pages.dev/?utm_source=github-ecpr), from the maintainer of this repository, has a free offline trial: a single HTML file that you save and open with Wi-Fi off ([watch the 60-second offline demo on YouTube](https://youtu.be/KFa7Wg8uEYQ)). It checks an existing `.xml` file or your filled-in templates and lists every error and warning. The XML it previews covers only the first employee, with personal details hidden. The full converter is a paid product ($99, one time).

Whichever tool you use, compare the numbers with your payroll before you submit. For files with **fewer than 250 employees**, choose the DIR portal's draft option so you can review the result first. DIR's FAQ says a file with more than 250 employees is submitted instead, even if you choose to review it, so check a large file before you upload it.

## Disclaimer

This project is independent. It isn't affiliated with or endorsed by the California Department of Industrial Relations. It isn't legal, tax or payroll advice. DIR can change its schema and rules, so check the official documents before you file.

## License

[MIT](LICENSE). The license covers the files in this repository, not DIR's schema or documents.
