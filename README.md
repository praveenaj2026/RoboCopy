# RoboCopy - Easy File Copy Tool

A Windows 11 desktop application that simplifies file copying by providing a click-based interface over ROBOCOPY. The app abstracts all command-line complexity, offers reliable and resumable copy operations, displays real-time progress, and logs results.

## Features

- **Easy-to-use GUI**: Modern Windows 11-style interface with folder browsers and checkboxes
- **ROBOCOPY Power**: Leverages Windows' built-in ROBOCOPY for maximum reliability
- **Real-time Progress**: Shows file-by-file progress with transfer rates and estimated time
- **Configuration Abstraction**: No need to memorize ROBOCOPY flags - use simple checkboxes
- **Preset Modes**: Backup, Mirror, and Fast copy presets for common scenarios
- **Comprehensive Logging**: Detailed logs for troubleshooting and audit trails
- **Safety Features**: Confirmation dialogs for destructive operations

## Architecture

The application is built in PowerShell with a modular architecture:

### Phase 1: Core Engine (`RoboCopyEngine.ps1`)
- `Invoke-RoboCopy`: Main function for executing ROBOCOPY operations
- Error handling and exit code management
- Logging infrastructure
- Dry-run support

### Phase 2: Configuration Abstraction (`RoboCopyConfig.ps1`)
- `RoboCopyConfiguration` class for user-friendly settings
- Preset configurations (Backup, Mirror, Fast)
- Automatic ROBOCOPY command generation
- Validation and serialization

### Phase 3: Progress Monitoring (`RoboCopyProgress.ps1`)
- `RoboCopyProgress` class for real-time tracking
- ROBOCOPY output parsing
- Progress calculation and formatting
- Transfer rate monitoring

### Phase 4: GUI Interface (`RoboCopyGUI_Forms.ps1`)
- Windows Forms-based modern interface
- Folder browser dialogs
- Real-time progress display
- Start/Cancel/Log viewing controls

## Usage

### Command Line
```powershell
# Import the modules
. ".\RoboCopyConfig.ps1"
. ".\RoboCopyEngine.ps1"
. ".\RoboCopyProgress.ps1"

# Quick copy with preset
Copy-RoboQuick -Source "C:\Source" -Destination "D:\Backup" -Preset "Backup"

# Advanced usage with configuration
$config = New-RoboCopyConfiguration -Source "C:\Source" -Destination "D:\Backup" -Recursive $true -FastCopy $true
$result = Invoke-RoboCopyWithProgress -Configuration $config
```

### GUI
```powershell
# Launch the GUI
. ".\RoboCopyGUI_Forms.ps1"
Start-RoboCopyGUI
```

## Configuration Options

| Option | Description | ROBOCOPY Equivalent |
|---------|-------------|-------------------|
| Copy subfolders | Includes all subdirectories in the copy | `/E` |
| Fast copy | Uses multi-threading for faster transfers | `/MT:16` |
| Exact mirror | Deletes files in destination that don't exist in source | `/MIR` |
| Retries | Number of times to retry failed copies | `/R:3` |
| Wait time | Seconds to wait between retries | `/W:5` |

## Preset Configurations

### Backup
- Recursive: Yes
- Fast Copy: Yes
- Mirror: No
- Retries: 5
- Wait Time: 10 seconds
- Threads: 8

### Mirror
- Recursive: Yes
- Fast Copy: Yes
- Mirror: Yes
- Retries: 3
- Wait Time: 5 seconds
- Threads: 16

### Fast
- Recursive: Yes
- Fast Copy: Yes
- Mirror: No
- Retries: 1
- Wait Time: 1 second
- Threads: 32

## Testing

Run the test suites to verify functionality:

```powershell
# Test core engine
.\Test-Engine.ps1

# Test configuration
.\Test-Config.ps1

# Test progress monitoring
.\Test-Progress.ps1

# Test GUI components
.\Test-GUI.ps1
```

## File Structure

```
RoboCopy/
├── RoboCopyEngine.ps1          # Core ROBOCOPY wrapper
├── RoboCopyConfig.ps1          # Configuration abstraction
├── RoboCopyProgress.ps1        # Progress monitoring
├── RoboCopyGUI_Forms.ps1       # GUI interface
├── RoboCopyIntegrated.ps1       # Combined functionality
├── Test-Engine.ps1             # Engine tests
├── Test-Config.ps1             # Configuration tests
├── Test-Progress.ps1           # Progress tests
├── Test-GUI.ps1                # GUI tests
├── Plan.txt                    # Development plan
└── README.md                   # This file
```

## Requirements

- Windows 10/11
- PowerShell 5.1 or later
- ROBOCOPY (built into Windows)
- .NET Framework (for Windows Forms)

## Future Phases

- **Phase 5**: Optional 7-Zip integration for post-compression
- **Phase 6**: Enhanced safety features and polish
- **Phase 7**: Packaging as standalone EXE

## License

This project is provided as-is for educational and personal use.
