### [Back to Home](https://github.com/how-to-work-from-home/powershell/wiki)
The PowerShell script below will calculate your exact Birthday down to the second. Hope you find it useful 👍
```
#-------------------------------------------------------------------------------------------------#
# Title:          Birthday Calculator                                                             #
# Description:    Curious about your age down to the minute? This Age Calculator script is your   #
#                 go-to tool! Simply input your birthday, and voila! Find out not just your       #
#                 age in years, but also in months, days, hours, minutes, and even seconds.       #
#                 With precise calculations, it even determines the date of your next birthday    #
#                 and how many days remain until then. Whether it's for fun or a special          #
#                 occasion, this script provides a detailed breakdown of your age, helping you    #
#                 celebrate each moment of your life. Watch our video to learn how to use it      #
#                 and uncover the fascinating details of your journey through time!               #
# Author:         How To Work From Home                                                           #
#-------------------------------------------------------------------------------------------------#

Clear-Host

### Enter your Birthday, Anniversary, or any other Date in Month/Day/Year Format
$StartDate = Get-Date -Date "2/7/2024"

$CurrentDate = Get-Date -Date (Get-Date).Date
$DateDiff = $CurrentDate - $StartDate

# Calculate next birthday
$today = Get-Date

$nextBirthday = Get-Date -Year $today.Year -Month $StartDate.Month `
                         -Day $StartDate.Day -Hour 0 -Minute 0 -Second 0
if ($nextBirthday -lt $today) {
    $nextBirthday = $nextBirthday.AddYears(1)
}

# Calculate remaining days until next birthday
$daysUntilNextBirthday = ($nextBirthday - $today).Days + 1

# Calculate years, months, and days
$Years = $CurrentDate.Year - $StartDate.Year
$Months = $CurrentDate.Month - $StartDate.Month
$Days = $CurrentDate.Day - $StartDate.Day

# Adjust months and days
if ($Days -lt 0) {
    $Months--
    $Days += [datetime]::DaysInMonth($CurrentDate.Year, $CurrentDate.Month - 1)
}

# Adjust years and months
if ($Months -lt 0) {
    $Years--
    $Months += 12
}

# Calculate age in months
$monthsOld = 0
$currentDate = $StartDate

while ($currentDate -lt $today) {
    $currentDate = $currentDate.AddMonths(1)
    $monthsOld++
}

# Adjust for edge case where we went past the current date
if ($currentDate -gt $today) {
    $monthsOld--
}

# Calculate age in days
$daysOld = (New-TimeSpan -Start $StartDate -End $today).Days

# Calculate age in hours
$hoursOld = [math]::round((New-TimeSpan -Start $StartDate -End $today).TotalHours)

# Calculate age in minutes
$minutesOld = $hoursOld * 60

# Calculate age in seconds
$secondsOld = $minutesOld * 60


# Modify the output based on singular or plural form
$yearsText = if ($Years -eq 1) {"Year"} else {"Years"}
$monthsText = if ($Months -eq 1) {"Month"} else {"Months"}
$daysText = if ($Days -eq 1) {"Day"} else {"Days"}

Write-Host ("·" * 65)
Write-Host ("`r`n{0,15}Exactly...how old are you?`r`n" -f "")
Write-Host ("·" * 65)`r`n`r`n
Write-Host "Birthday Date                $($StartDate.ToString('M/d/yyyy'))"
Write-Host ("·" * 65)
Write-Host "Current Date                 $($today.ToString('M/d/yyyy'))"
Write-Host ("·" * 65)
Write-Host "Next Birthday Date           $($nextBirthday.ToString('MM/dd/yyyy'))"
Write-Host ("·" * 65)
Write-Host "Current Age                  $Years $yearsText $Months $monthsText and $Days $daysText"
Write-Host ("·" * 65)
Write-Host "Years old                    $($Years)"
Write-Host ("·" * 65)
Write-Host "Months old                   $($monthsOld)"
Write-Host ("·" * 65)
Write-Host ("Days old                     {0:N0}" -f $daysOld)
Write-Host ("·" * 65)
Write-Host ("Hours old                    {0:N0}" -f $hoursOld)
Write-Host ("·" * 65)
Write-Host ("Minutes old                  {0:N0}" -f $minutesOld)
Write-Host ("·" * 65)
Write-Host ("Seconds old                  {0:N0}" -f $secondsOld)
Write-Host ("·" * 65)
Write-Host "Next Birthday is in          $($daysUntilNextBirthday) days"
Write-Host ("·" * 65)
Write-Host "You were born on a           $($StartDate.DayOfWeek)"
Write-Host ("·" * 65)`r`n`r`n
```