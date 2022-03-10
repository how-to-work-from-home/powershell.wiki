### [Back to Home](https://github.com/how-to-work-from-home/powershell/wiki)
The PowerShell script below will calculate your current salary and compare it to the new salary. Hope you find it useful 👍
```
#-------------------------------------------------------------------------------------------------#
# Title:          Salary Calculator                                                               #
# Description:    Calculates the current and future Salary and compares the difference.           #
#                 Creates a report based on different Payroll periods and shows the following:    #
#                   - Salary                                                                      #
#                   - Hourly Wage                                                                 #
#                   - Gross TOTAL                                                                 #
#                   - Tax deduction                                                               #
#                   - NET PAY                                                                     #
#                   - Salary Increase Percentage                                                  #
# Author:         How To Work From Home                                                           #
#-------------------------------------------------------------------------------------------------#

Clear-Host

### Input Variable Values
$salary =       25000
$newSalary =    32500
$tax =          0.23
$payroll =      1

### Most common payroll periods
# [1] Weekly          (Salary / 52 weeks)
# [2] Bi-Weekly       (Salary / 26 weeks)
# [3] Monthly         (Salary / 12 months)
# [4] Semi-Monthly    (Salary / 24 weeks)


### Payroll Period Calculation [DO NOT EDIT]
If ($payroll -eq 1) {
    $GrossTOTAL = $salary / 52
    $payrollString = "Weekly"
    $newGrossTOTAL = $newSalary / 52
}
ElseIf ($payroll -eq 2) {
    $GrossTOTAL = $salary / 26
    $payrollString = "Bi-Weekly"
    $newGrossTOTAL = $newSalary / 26
}
ElseIf ($payroll -eq 3) {
    $GrossTOTAL = $salary / 12
    $payrollString = "Monthly"
    $newGrossTOTAL = $newSalary / 12
}
ElseIf ($payroll -eq 4) {
    $GrossTOTAL = $salary / 24
    $payrollString = "Semi-Monthly"
    $newGrossTOTAL = $newSalary / 24
}
Else {
    ""
    "*** Error: Please select 1 - 4 ***"
    ""
    Break
}


### Logic Operations/Calculations [DO NOT EDIT]
$hoursYearly = 2080
$hourlyRate = $salary / $hoursYearly
$taxDeduction = $GrossTOTAL * $tax
$netPay = [Math]::Round($GrossTOTAL, 2) - [Math]::Round($taxDeduction, 2)
$newHourlyRate = $newSalary / $hoursYearly
$newTaxDeduction = $newGrossTOTAL * $tax
$newNetPay = [Math]::Round($newGrossTOTAL, 2) - [Math]::Round($newTaxDeduction, 2)
$diffSalary = $newSalary - $salary
$diffHourlyRate = $newHourlyRate - $hourlyRate
$diffGrossTotal = $newGrossTOTAL - $GrossTOTAL
$diffTaxDeduction = $newTaxDeduction - $taxDeduction
$diffNetPay = $newNetPay - $netPay
$percentSalaryIncrease = $diffSalary / $salary


### Formatting to Currency and Percentage [DO NOT EDIT]
$formattedSalary = "{0:C}" -f $salary
$formattedHourlyRate = "{0:C}" -f $hourlyRate
$formattedTaxDeduction = "{0:C}" -f $taxDeduction
$formattedNetPay = "{0:C}" -f $netPay
$formattedTax = "{0:P1}" -f $tax
$formattedTOTAL = "{0:C}" -f $GrossTOTAL
$formattedNewSalary = "{0:C}" -f $newSalary
$formattedNewHourlyRate = "{0:C}" -f $newHourlyRate
$formattedNewTOTAL = "{0:C}" -f $newGrossTOTAL
$formattedNewTaxDeduction = "{0:C}" -f $newTaxDeduction
$formattedNewNetPay = "{0:C}" -f $newNetPay
$formattedDiffSalary = "{0:C}" -f $diffSalary
$formattedDiffHourlyRate = "{0:C}" -f $diffHourlyRate
$formattedDiffGrossTotal = "{0:C}" -f $diffGrossTotal
$formattedDiffTaxDeduction = "{0:C}" -f $diffTaxDeduction
$formattedDiffNetPay = "{0:C}" -f $diffNetPay
$formattedPercentSalaryIncrease = "{0:P1}" -f $percentSalaryIncrease


### Padding for Output Formatting [DO NOT EDIT]
$pad1 = "".PadLeft(17)
$pad2 = "".PadLeft(44)
$pad3 = "".PadLeft(14)


### Output [DO NOT EDIT]
$output = $(
    $pad1 + "SALARY CALCULATOR"
    ""
    $pad2 + "Current" + $pad3 + "Future" + $pad3 + " Difference"
    $pad2 + "-------" + $pad3 + "------" + $pad3 + " ----------"
    Write-Output $("Salary .................................... {0,-20} {1,-20} {2,-20}" -f $formattedSalary, $formattedNewSalary, $formattedDiffSalary)
    Write-Output $("Hourly Wage ............................... {0,-20} {1,-20} {2,-20}" -f $formattedHourlyRate, $formattedNewHourlyRate, $formattedDiffHourlyRate)
    Write-Output $("Gross TOTAL ............................... {0,-20} {1,-20} {2,-20}" -f $formattedTOTAL, $formattedNewTOTAL, $formattedDiffGrossTotal)
    Write-Output $("Tax deduction ............................. {0,-20} {1,-20} {2,-20}" -f $formattedTaxDeduction, $formattedNewTaxDeduction, $formattedDiffTaxDeduction)
    Write-Output $("NET PAY ................................... {0,-20} {1,-20} {2,-20}" -f $formattedNetPay, $formattedNewNetPay, $formattedDiffNetPay)
    ""
    ""
    Write-Output $("Overview")
    Write-Output $("--------")
    Write-Output $("Payroll Period ............................ {0,-20}" -f $payrollString)
    Write-Output $("Tax Percentage ............................ {0,-20}" -f $formattedTax)
    Write-Output $("Salary Increase ........................... {0,-20}" -f $formattedPercentSalaryIncrease)
    "")
$output
$output | clip
```