### [Back to Home](https://github.com/how-to-work-from-home/powershell/wiki)
The PowerShell script below will Print the current Month Calendar and highlight the current day. Hope you find it useful 👍
```
#------------------------------------------------------------------------------#
# Title:          PowerShell Calendar Magic                                    #
# Description:    Prints current Month Calendar and highlights current day.    #
# Author:         How To Work From Home                                        #
#------------------------------------------------------------------------------#

Clear-Host
function Get-Cal ($year = (Get-Date).Year,$month = (Get-Date).Month) {
    $datetimeformatted = New-Object System.Globalization.DateTimeFormatInfo
    $shortdaynames = $datetimeformatted.AbbreviatedDayNames | ForEach-Object {" {0}" -f $_.Substring(0,2)}

    $header = "$($datetimeformatted.MonthNames[$month-1]) $year"
    $header = (" "*([math]::abs(21-$header.length) / 2))+$header
    $header+=(" "*(21-$header.length))

    Write-Host $header
    Write-Host (-join $shortdaynames)
    $daysInMonth = [DateTime]::DaysInMonth($year,$month)

    $dayOfWeek =(New-Object DateTime $year,$month,1).dayOfWeek.value__
    $today=(Get-Date).Day

    for ($i = 0; $i -lt $dayOfWeek; $i++) {Write-Host (" "*3) -NoNewline}
    for ($i = 1; $i -le $daysInMonth; $i++)
    {
        if ($today -eq $i) {Write-Host ("{0,3}" -f $i) -NoNewline -BackgroundColor red -ForegroundColor white}
        else {Write-Host ("{0,3}" -f $i) -NoNewline}

        if ($dayOfWeek -eq 6) {Write-Host}
        $dayOfWeek = ($dayOfWeek + 1) % 7
    }
    if ($dayOfWeek -ne 0) {Write-Host}
}

Get-Cal
```