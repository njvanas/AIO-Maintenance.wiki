# AIO Maintenance Application Roadmap - Version 1 (V1)

## Core Features
### 1. Script Management
* Add, delete, and view scripts directly within the application.
* Supported Formats: .bat and .ps1 scripts.
* Default Directory: C:\BAT for storing and managing scripts.
* Preloaded Scripts:
> * Reset Windows Update Cache
> * DISM Health Restore
> * Clear Browser Cache and Cookies
> * Empty Recycle Bin
> * Empty Downloads Folder
> * Windows 11 Activation
> * Office 2021 Activation

### 2. Script Execution
* Execute scripts with output displayed in a status pane.
* Support for running:
> * PowerShell (.ps1) scripts
> * Batch (.bat) scripts
* Run as Admin: Execute scripts with elevated privileges via a dedicated button.

### 3. Error Handling and Logging
* Detailed error messages displayed in the status pane for script failures.
* Error Logs:
> * Automatically saved to the C:\BAT\Error folder.
> * Automatically creates the Error directory if it does not exist.

### 4. Progress Tracking
* Progress Bar: Tracks execution progress and displays completion status.
* Support for concurrent or queued script execution with individual progress tracking.

### 5. Theming
* Dark and Light Modes: Toggle between themes for better user experience.

### 6. Drag-and-Drop Support
* Drag and drop .bat and .ps1 files directly into the application to add them to the script list.

## User Interface (UI) Features
### Split View Layout
1. Left Pane: Displays the list of available scripts.
1. Right Pane: Text editor for viewing and editing the selected script.
1. Bottom Pane: Real-time status log for updates and errors during script execution.

### Toolbar Buttons
* Run: Execute the selected script.
* Run as Admin: Execute the selected script with administrator privileges.
* Add: Import new scripts into the application.
* Delete: Remove scripts from the list.
* Toggle Theme: Switch between dark and light modes.

### Logs Access
* Open the C:\BAT\Error folder directly from the application to view error logs.

### Preloaded Scripts
The application includes the following ready-to-use maintenance scripts:

1. Reset Windows Update Cache: Clears Windows update caches and resets related services.
1. DISM Health Restore: Uses DISM to restore system health.
1. Clear Browser Cache and Cookies: Template script for clearing browser cache and cookies.
1. Empty Recycle Bin: Deletes contents of the Windows Recycle Bin.
1. Empty Downloads Folder: Deletes all files from the user’s Downloads folder.
1. Windows 11 Activation: Activates Windows 11 using KMS.
1. Office 2021 Activation: Activates Microsoft Office 2021 using KMS.