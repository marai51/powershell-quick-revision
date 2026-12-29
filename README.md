# PowerShell Quick Revision Guide (Beginner Friendly)

A simple, single-file guide to Windows PowerShell commands and scripting. Every section explains what a command does in plain English, common flags/parameters, and copy-ready examples.

## Quick Tip Before You Start
- **PowerShell is mostly case-insensitive**, but exact paths and REST API payloads still matter.
- **Verb-Noun naming:** Commands follow `Verb-Noun` style (like `Get-ChildItem`, `New-Item`, `Set-Content`).
- **Stop a stuck command:** Press `Ctrl + C`.
- **Tab completion:** Type `Get-Ch` and press `Tab` to autocomplete.

## Table of Contents
- [1. Moving Around & Listing Files](#1-moving-around--listing-files)
- [2. Creating, Copying, Moving & Deleting](#2-creating-copying-moving--deleting)
- [3. Reading, Writing & Searching Text](#3-reading-writing--searching-text)
- [4. Variables, Arrays & Hashtables](#4-variables-arrays--hashtables)
- [5. Conditions, Loops & Functions](#5-conditions-loops--functions)
- [6. Objects, Pipelines & Filtering](#6-objects-pipelines--filtering)
- [7. Encoding, JSON, Base64 & API Calls](#7-encoding-json-base64--api-calls)
- [8. Processes, Services & System Info](#8-processes-services--system-info)
- [9. Common Beginner Mistakes & Fixes](#9-common-beginner-mistakes--fixes)
- [10. Quick Self-Check Quiz](#10-quick-self-check-quiz)

---

## 1. Moving Around & Listing Files

### `Get-Location` / `pwd` -- "Where am I right now?"
Prints your current folder path.
```powershell
pwd
Get-Location
```

### `Set-Location` / `cd` -- "Go into a folder"
```powershell
cd C:\revision
cd ..
cd ~
```

### `Get-ChildItem` / `ls` / `dir` -- "Show files and folders"
- `-Force` = include hidden or system files.
- `-Recurse` = search subfolders too.
```powershell
ls
Get-ChildItem -Force
Get-ChildItem C:\revision -Filter *.ps1 -Recurse
```

---

## 2. Creating, Copying, Moving & Deleting

### `New-Item` -- "Create a file or folder"
```powershell
New-Item -ItemType Directory -Force -Path C:\revision\demo
New-Item -ItemType File -Path C:\revision\demo\notes.txt
```

### `Copy-Item` / `cp` -- "Copy and paste"
```powershell
Copy-Item notes.txt notes.bak.txt
Copy-Item -Recurse -Force src dst
```

### `Move-Item` / `mv` -- "Move or rename"
```powershell
Move-Item old.txt new.txt
Move-Item new.txt C:\revision\demo\
```

### `Remove-Item` / `rm` -- "Delete files or folders"
- `-Confirm` = asks before deleting (great while learning).
```powershell
Remove-Item temp.txt -Confirm
Remove-Item -Recurse -Force old_folder
```

---

## 3. Reading, Writing & Searching Text

### `Get-Content` -- "Read a file"
- `-Raw` = read the entire file as one single string.
- `-Tail 20` = show the last 20 lines (like `tail -n 20`).
```powershell
Get-Content notes.txt
Get-Content app.log -Tail 20 -Wait
```

### `Set-Content` vs `Add-Content` -- "Overwrite vs append"
```powershell
Set-Content notes.txt "First line"
Add-Content notes.txt "Second line"
```

### `Select-String` -- "Search inside files (like `grep`)"
```powershell
Select-String -Path *.log -Pattern "ERROR"
```

---

## 4. Variables, Arrays & Hashtables

- Variables start with `$` (example: `$name = "Manish"`).
- Double quotes `"..."` expand variables; single quotes `'...'` keep text literal.
```powershell
$owner   = "marai51"
$retries = 3
$files   = @("a.txt", "b.txt")
$payload = @{ name = "demo"; public = $true }
$payload.name
```

---

## 5. Conditions, Loops & Functions

```powershell
if (Test-Path "README.md") {
    "README exists"
} else {
    "Missing README"
}

foreach ($item in @("one", "two", "three")) {
    Write-Host "Item: $item"
}

function Get-Greeting {
    param([string]$User)
    "Hello, $User"
}
Get-Greeting -User "marai51"
```

---

## 6. Objects, Pipelines & Filtering

PowerShell passes **objects** (not just raw text) through `|`.
```powershell
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 Name, Id
Get-ChildItem | Where-Object { $_.Length -gt 1KB }
```

---

## 7. Encoding, JSON, Base64 & API Calls

```powershell
# UTF-8 without BOM (avoids weird characters in Git/APIs)
$utf8NoBom = [System.Text.UTF8Encoding]::new($false)
[System.IO.File]::WriteAllText("out.txt", "Hello", $utf8NoBom)

# JSON round-trip
$json = @{ branch = "main"; squash = $true } | ConvertTo-Json -Compress
$obj  =$json | ConvertFrom-Json

# Base64 for GitHub Contents API
$b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes("README.md"))
```

---

## 8. Processes, Services & System Info

```powershell
$PSVersionTable.PSVersion
Get-Process | Select-Object -First 10
Get-Service -Name "*ssh*"
Test-NetConnection github.com -Port 443
Get-ExecutionPolicy -List
```

---

## 9. Common Beginner Mistakes & Fixes
1. **Parser errors on `!` or `[...]`:** Never paste Markdown badges or raw URLs directly into the PowerShell prompt; write them to a file.
2. **Script blocked by execution policy:** Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` or test with a one-line command first.
3. **Unexpected variable expansion:** Use single quotes `'$var'` when you want literal `$var` text.
4. **BOM issues in cross-platform files:** Use `[System.Text.UTF8Encoding]::new($false)` instead of `Out-File` defaults on Windows PowerShell 5.1.

---

## 10. Quick Self-Check Quiz
- **Q1:** Which command lists files in the current folder? **A:** `Get-ChildItem` (or `ls`).
- **Q2:** How do you convert a PowerShell hashtable to compact JSON? **A:** `ConvertTo-Json -Compress`.
- **Q3:** How do you check whether a file path exists? **A:** `Test-Path <path>`.
- **Q4:** Which quotes prevent `$variable` expansion? **A:** Single quotes (`'...'`).
- **Q5:** How do you check your PowerShell version? **A:** `$PSVersionTable.PSVersion`.