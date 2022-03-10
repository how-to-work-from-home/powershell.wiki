### [Back to Home](https://github.com/how-to-work-from-home/powershell/wiki)
Here are some random and useful PowerShell scripts. Hope you find it useful 👍
```
#-----------------------------------------------------------#
# Title:          Alphabet - Lower Case                     #
# Description:    Lower case alphabet in horizontal mode    #
# Author:         How To Work From Home                     #
#-----------------------------------------------------------#

cls
$a = @()
97..122 | ForEach-Object{$a += [char]$_}
$a -join " "
$a -join " " | clip
```

```
#-----------------------------------------------------------#
# Title:          Alphabet - Upper Case                     #
# Description:    Upper case alphabet in horizontal mode    #
# Author:         How To Work From Home                     #
#-----------------------------------------------------------#

cls
$A = @()
65..90 | ForEach-Object{$A += [char]$_}
$A -join " "
$A -join " " | clip
```

```
#-----------------------------------------------------------------------------#
# Title:          Alphabet Lower Case Vertical - GridView                     #
# Description:    Alphabet in Column Style Lower Case - Output to Gridview    #
# Author:         How To Work From Home                                       #
#-----------------------------------------------------------------------------#

cls
$alph=@()
97..122|foreach-object{$alph += [char]$_}
$count = ($alph).Count
$alph | Out-GridView -Title "Alphabet Lower Case - Total Count: $count"
$alph | clip
```

```
#-----------------------------------------------------------------------------#
# Title:          Alphabet Upper Case Vertical - GridView                     #
# Description:    Alphabet in Column Style Upper Case - Output to Gridview    #
# Author:         How To Work From Home                                       #
#-----------------------------------------------------------------------------#

cls
$ALPH=@()
65..90|foreach-object{$ALPH += [char]$_}
$count = ($ALPH).Count
$ALPH | Out-GridView -Title "Alphabet Upper Case - Total Count: $count"
$ALPH | clip
```

```
#---------------------------------------------------------#
# Title:          Array - Looping                         #
# Description:    Loops through the array of numbers x    #
# Author:         How To Work From Home                   #
#---------------------------------------------------------#

cls
$array = for ($i=1; $i -lt 11; $i++) {
	"This is line number " + $i
}
$array
```

```
#-------------------------------------------------------------------------------------#
# Title:          Create Folder and Subfolders                                        #
# Description:    This script creates a folder with the specified year,               #
#                 then it goes to create a subfolder within each month folder         #
# Author:         How To Work From Home                                               #
#-------------------------------------------------------------------------------------#

cls
$rootFolder = "C:\temp\PowerShell\Demo1\"
$year = 2021
$subFolder = "\Monthly Log"
1..12 | % {New-Item -Name (Get-Date).AddMonths($_).ToString("MM-MMM-$year") $rootFolder$year -ItemType directory}
foreach($folder in (Get-ChildItem $rootFolder$year -directory)){
    new-item -ItemType directory -Path ($folder.fullname + $subFolder)
}
Invoke-Item $rootFolder
```

```
#---------------------------------------------------------------------------------#
# Title:          Create Folders named 1-#                                        #
# Description:    Creates Folders named 1 through # in the specified directory    #
# Author:         How To Work From Home                                           #
#---------------------------------------------------------------------------------#

cls
1..12 | foreach $_{New-item "C:\temp\PowerShell\Demo2\" -ItemType directory -Name $_}
Invoke-Item "C:\temp\PowerShell\Demo2\"
```

```
#-------------------------------------------------------------------------#
# Title:          Create Folders named A-Z                                #
# Description:    Creates Folders named A-Z in the specified directory    #
# Author:         How To Work From Home                                   #
#-------------------------------------------------------------------------#

ls
65..90 | % {(“{0}” -f [char]$_)} | foreach $_{New-item "C:\temp\PowerShell\Demo3\" -ItemType directory -Name $_}
Invoke-Item "C:\temp\PowerShell\Demo3\"
```

```
#-------------------------------------------------------------------------------------------------#
# Title:          Create Text File with alphabet in Column and Row Style                          #
# Description:    Cool script creates a Text file with alphabet A-Z in a column style             #
#                 then converts the file into a row style and adds a comma between each letter    #
# Author:         How To Work From Home                                                           #
#-------------------------------------------------------------------------------------------------#

cls
$alph=@()
65..90|foreach-object{$alph += [char]$_}
$alph
$originalFile = "C:\temp\PowerShell\Demo4\alphabet.txt"
Out-File -FilePath $originalFile -InputObject $alph -Force
$my_file = $originalFile
$out_file = "C:\temp\PowerShell\Demo4\alphabet_newSorted.txt"
(Get-Content -Path $my_file) -join ", " | Set-Content -Path $out_file
Invoke-Item "C:\temp\PowerShell\Demo4\"
```

```
#--------------------------------------------------------------------------------#
# Title:          String to Binary                                               #
# Description:    Converts string and numeric value to Binary Decimals           #
#                 Link to Binary Translator: https://www.binarytranslator.com    #
# Author:         How To Work From Home                                          #
#--------------------------------------------------------------------------------#

cls
$test = [System.Text.Encoding]::UTF8.GetBytes("Hello, and thanks for watching! Please subscribe :)") | 
%{ [System.Convert]::ToString($_,2).PadLeft(8,'0') }
$test
[system.Diagnostics.Process]::Start("firefox","https://www.binarytranslator.com")        # Change binary to text, paste the binary code, and see the text
$test | clip
```