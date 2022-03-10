### [Back to Home](https://github.com/how-to-work-from-home/powershell/wiki)
Here are some of my favorite PowerShell scripts. Hope you find it useful 👍
```
#----------------------------------------------------------------------------------#
# Title:          Date Range                                                       #
# Description:    Lists Days with Dates based on Date Range. Output to GridView    #
# Author:         How To Work From Home                                            #
#----------------------------------------------------------------------------------#

Clear-Host

$startDate = get-date "1/1/2020"
$endDate = get-date "12/31/2020"
 
$output = for ( $i = $startDate; $i -le $endDate; $i=$i.AddDays(1) )  { 
    $i.ToString("ddd`t`tMM/dd/yyyy")
}

$count = ($output).Count

$output | Out-GridView -Title "Date Range - Total Count: $count"
$output | clip
```

```
#--------------------------------------------------------------------#
# Title:          Names of the days of the week                      #
# Description:    Prints the weekday names and seperated by comma    #
# Author:         How To Work From Home                              #
#--------------------------------------------------------------------#

Clear-Host

$a = new-object system.globalization.datetimeformatinfo
$b = $a.DayNames
$b -join ", "
$b -join ", " | clip
```

```
#--------------------------------------------------------------------------------#
# Title:          Dynamic Random Password Generator                              #
# Description:    Generates a random password based on the specified criteria    #
# Author:         How To Work From Home                                          #
#--------------------------------------------------------------------------------#

Clear-Host

$PasswordLength = 20                  # Max 88

$UpperCaseLetters = (65..90)          # Upper case letters A-Z
$LowerCaseLetters = (97..122)         # Lower case letters a-z
$NumbersZeroThroughNine = (48..57)    # Numbers 0-9
$SpecialCharacters = (33..47)         # Special characters
$MoreSpecialCharacters = (58..64)     # More special characters
$CurlyBrackets = (123..126)           # Curly brackets

$a = -join ($UpperCaseLetters + 
            $LowerCaseLetters + 
            $NumbersZeroThroughNine | 
Get-Random -Count $PasswordLength | % {[char]$_})
$a
$a | clip
```

```
#------------------------------------------------------------------------------------------------#
# Title:          Filename Search                                                                #
# Description:    Search filenames in directories, including hidden files. Output to CSV file    #
# Author:         How To Work From Home                                                          #
#------------------------------------------------------------------------------------------------#

Clear-Host

$folderPath = "C:\temp\PowerShell\Demo and Random Scripts\Take-Two\Search Folder\*"
$fileName = '*hidden*'
$resultPath = "C:\temp\PowerShell\Demo and Random Scripts\Take-Two\Result Folder"
$result = (Get-Date -Format dddd-MMM-dd-yyyy--hh.mm.ss.tt) + ".csv"

get-childitem -Force $folderPath -Filter $fileName -Recurse | where {!$_.PSIsContainer} | 
select-object FullName, LastWriteTime, Length | Sort-Object FullName | 
export-csv -notypeinformation -path $resultPath\$result | % {$_.Replace('"','')}
Invoke-Item $resultPath\$result
```

```
#------------------------------------------------------------------------------------------------#
# Title:          Filename Search                                                                #
# Description:    Search filenames in directories, including hidden files. Output to GridView    #
# Author:         How To Work From Home                                                          #
#------------------------------------------------------------------------------------------------#

Clear-Host

$folderPath = "C:\temp\PowerShell\Demo and Random Scripts\Take-Two\Search Folder\*"
$fileName = '*file*'

$output = get-childitem -Force $folderPath -Filter $fileName -Recurse | where {!$_.PSIsContainer} | 
select-object FullName, LastWriteTime, Length | Sort-Object FullName

$count = ($output).Count
$output | Out-GridView -Title "File Name Search Results - Total Count: $count"
```

```
#------------------------------------------------------------------------------------#
# Title:          Find Words within Files                                            #
# Description:    Searches for Pattern within files such as .txt, .log, .sql, etc    #
#                 Output is in GridView                                              #
# Author:         How To Work From Home                                              #
#------------------------------------------------------------------------------------#

Clear-Host

$folderPath = "C:\temp\PowerShell\Demo and Random Scripts\Take-Two\Search Folder\*"
$pattern = "345"

Get-ChildItem $folderPath -recurse |
Select-String -pattern $pattern |
Select Path, Placeholder, LineNumber, Line, Pattern, Context, Matches |
Out-GridView
```

```
#---------------------------------------------------------------------------------------#
# Title:          Folder Search                                                         #
# Description:    Searches for Folders and Folders within and allows wildcard search    #
#                 Also, searches Hidden Folders - Output is in GridView                 #
# Author:         How To Work From Home                                                 #
#---------------------------------------------------------------------------------------#

Clear-Host

$folderPath = "C:\temp\PowerShell\Demo and Random Scripts\Take-Two\Search Folder\*"
$folderName = '*sec*'

$output = Get-ChildItem -Force $folderPath -recurse | 
Where-Object {$_.PSIsContainer -eq $true -and $_.Name -like $folderName} | 
Select-Object FullName, LastWriteTime, Name | Sort-Object FullName

$count = ($output).Count
$output | Out-GridView -Title "Folder Directory Search Results - Total Count: $count"
```

```
#----------------------------------------------------------------------#
# Title:          Generate 1-100                                       #
# Description:    Generates numbers 1-100 which is comma seperated     #
#                 First section is horizontal (comma seperated)        #
#                 Second section is vertical (no comma)                #
# Author:         How To Work From Home                                #
#----------------------------------------------------------------------#

# Highlight + F8 (Horizontal comma seperated)
Clear-Host
$a = 1..100
$a -join ", "
$a -join ", " | clip

# Highlight + F8 (Vertical no comma)
Clear-Host
$b = 1..100
$b -join ", "
$b | clip
```

```
#----------------------------------------------------------------------------------------------------#
# Title:          Read data from Excel and print it in PowerShell                                    #
# Description:    This script will read the data from Excel file and print all data on the consle    #
# Author:         How To Work From Home                                                              #
#----------------------------------------------------------------------------------------------------#

Clear-Host

### Declare the file path and sheet name
$file = "C:\temp\PowerShell\Demo and Random Scripts\Take-Two\ExcelForPowerS.xlsx"
$sheetName = "Sheet1"

### Create an instance of Excel. Application and Open Excel File
$objExcel = New-Object -ComObject Excel.Application
$workbook = $objExcel.Workbooks.Open($file)
$sheet = $workbook.Worksheets.Item($sheetName)
$objExcel.Visible=$false

#### Count max rows
$rowMax = ($sheet.UsedRange.Rows).count

#### Declare the starting positions
$rowName,$colName = 1,1
$rowAge,$colAge = 1,2
$rowCity,$colCity = 1,3

for ($i=1; $i -le $rowMax-1; $i++)
{
$name = $sheet.Cells.Item($rowName+$i,$colName).text
$age = $sheet.Cells.Item($rowAge+$i,$colAge).text
$city = $sheet.Cells.Item($rowCity+$i,$colCity).text

### Output
Write-Host ("My Name is: "+$name)
Write-Host ("My Age is: "+$age)
Write-Host ("I live in: "+$city)
Write-Host (".......................")
}

#### Close Excel File
$objExcel.quit()
```