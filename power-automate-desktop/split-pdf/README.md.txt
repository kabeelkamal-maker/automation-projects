# Split PDF with Power Automate Desktop

## Problem
Splitting a PDF manually into separate files takes time and can cause mistakes.

## Solution
This Power Automate Desktop flow asks the user to select a PDF file and an output folder. It then extracts each page into a separate PDF file.

## Tools Used
- Power Automate Desktop
- PDF actions
- Loops
- Variables
- Error handling

## How It Works
1. Select the PDF file.
2. Select the output folder.
3. Create a new folder for the split files.
4. Extract page 1.
5. Increase the page number.
6. Repeat until all pages are extracted.
7. Stop when PAD reaches a page that does not exist.

## Output Example
Report_Page_1.pdf
Report_Page_2.pdf
Report_Page_3.pdf

## What I Learned
- Variables
- Loops
- File properties
- Error handling
