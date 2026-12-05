# Fictional reference: Hoursheet

Hoursheet is an imaginary CLI that helps payroll reviewers catch missing rates before exporting a timesheet. The entire example is below. The commands and output are illustrative capture records.

**Viewer decision.** Can Jamie send this timesheet to payroll? The first scan blocks export because one worker is missing a rate. Jamie adds the rate and reruns the same scan. The new result supports a claim about this timesheet passing the rate check.

```text
$ hoursheet review week.csv
BLOCKED  Avery: hourly rate missing
exit 1

$ hoursheet set-rate week.csv --worker Avery --hourly 28
UPDATED  Avery: hourly rate 28.00
exit 0

$ hoursheet review week.csv
READY  3 workers; all rates present
exit 0
```

| Beat | Screen | Voice-over |
| --- | --- | --- |
| Introduce | Hoursheet · review a payroll timesheet | “Hoursheet helps payroll reviewers spot incomplete timesheets before export.” |
| Set up | Jamie · Friday payroll | “Jamie is checking this week’s file before sending it to payroll.” |
| Prove | The failed scan, rate update, then the repeated scan | “Avery is missing a rate. Jamie adds it, then runs the same check. All three workers now have rates.” |
| Close | Review a sample timesheet | “Try the check on a sample file.” |

Show the same file and command before and after the rate change. Hold the failed row while it is explained, then show the new result. Preview the result and the smallest status label at the intended viewing size. The rate check establishes readiness for this validation step. In a real run, confirm any claims about payroll or export against further recorded evidence.
