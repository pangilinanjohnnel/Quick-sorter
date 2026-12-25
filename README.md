# Quick File Sorter

Ever wanted to sort a large number of files and got lost trying to figure out which is which?

Quick File Sorter may help.

## What is this app?

Quick File Sorter is a desktop application that automatically organizes files into folders based on their file types.

## How does this app work?

It scans the selected folder, identifies file extensions, groups files by category, and moves them into corresponding folders.

- PDFs
- Word Documents
- Excel Files
- PowerPoint Files
- Images
- Videos
- Audio
- Archives
- Other Files

## How to use this app?

1. Open Quick File Sorter.
2. Click **Choose folder**.
3. Select the folder containing your files.
4. Click **Sort files** to preview the results.
5. Click **Yes** to confirm.
6. Wait for sorting to finish.

## Constraints of this app

- Only sorts files directly inside the selected folder.
- Does not sort files inside subfolders.
- Moves files instead of copying them.
- Does not overwrite existing files.
- Categorizes files based on their extensions.
- Files with unsupported extensions go into **Other Files**.

## Does it work on Windows only?

The app is currently distributed as a Windows executable (`.exe`). The original Python application uses Tkinter, which also supports macOS and Linux, but those versions have not been packaged or tested.

## Does anyone need Python to use it?

No. The standalone `.exe` version includes the necessary Python components. Users do not need to install Python.
