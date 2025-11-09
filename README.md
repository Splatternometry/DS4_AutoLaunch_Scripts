e# DS4 Auto-Launch Scripts

Batch scripts to automate DS4Windows startup, error logging, and PlayStation controller setup.

## Features
- Auto-kills stuck DS4Windows processes
- Launches DS4Windows with admin rights
- Optional error logging to desktop
- Designed specifically for PS4/PS5 controllers via DS4Windows

## Usage
1. Edit the path to your DS4Windows.exe
2. Save as `.bat` and run as administrator
3. Optional: Add to Task Scheduler or Startup folder for auto-launch

## Example Script
```bat
@echo off
taskkill /IM DS4Windows.exe /F
timeout /t 2
start "" "C:\Path\To\DS4Windows.exe"

