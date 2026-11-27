# Error Closure Dashboard - Refresh Feature

## Overview
The dashboard includes a "Refresh Data" button that allows loading data from the CSV file `Backlog Follow up Tracker.csv`.

## How to Use the Refresh Feature

### Step 1: Open the Dashboard
- Double-click `Error Closure Dashboard New Format.html` to open in Chrome or Edge

### Step 2: First Time Setup
- Click the **"Refresh Data"** button
- Select the CSV file: `Backlog Follow up Tracker.csv`
- Grant browser permission to access the file

### Step 3: Subsequent Refreshes
- Click **"Refresh Data"** again
- The file will load automatically without needing to select it again
- This works for the entire browser session

### Step 4: When Browser is Closed
- When you close and reopen the browser, you'll need to select the file again
- This is a browser security requirement

## CSV File Format
The CSV file must have these columns in order:
1. ErrorID
2. Country
3. Category
4. SubCategory
5. AssignedPOC
6. FeedbackChannel
7. Status
8. ErrorRemarks
9. Aging (numeric value)

## Technical Details
- Uses PapaParse library for CSV parsing
- Uses File System Access API for persistent file access
- Works in Chrome and Edge browsers
- First row is treated as header (skipped)
- Data is loaded into AUDIT_DATA array and updates all dashboard components

## Browser Compatibility
- ✅ Chrome
- ✅ Edge
- ❌ Firefox (falls back to file picker each time)
- ❌ Safari (falls back to file picker each time)
