# GaitScope v1.0

### A Unified Platform for Movement Analysis

GaitScope is a MATLAB-based movement analysis application developed by University of Delaware Biomedical Engineering Interdisciplinary Engineering Capstone Team 204 in collaboration with MathWorks.

The application provides an accessible, user-friendly platform for analyzing and comparing movement data from OpenCap and Kinovea in one place, without requiring programming experience or switching between multiple software tools.

GaitScope is available as a standalone desktop application for Windows and compatible macOS computers. A MATLAB installation or license is not required.

## Key Features

- OpenCap and Kinovea data import
- Interactive kinematic data visualization
- Automatic gait event detection
- Gait cycle normalization
- Multi-trial and participant comparison
- Interactive 3D movement visualization
- Comparison with published literature values
- Results and data export

## Download GaitScope

[Access the Official GaitScope Release](https://github.com/des1217/GaitScope/releases/latest)

Navigate to the Assets section of the release page and select the appropriate download for your operating system.

| Operating System | Download File |
|---|---|
| Windows | GaitScope_Installer.exe |
| macOS | GaitScope_v63_mac.zip |

## Windows Download and Installation

### System Requirements

- Compatible 64-bit Windows computer
- Internet connection for initial installation
- Sufficient storage space for MATLAB Runtime
- Administrator permissions may be required

### Installation Instructions

1. Download `GaitScope_Installer.exe` from the Assets section of the official release page.
2. Locate the downloaded installer in your Downloads folder.
3. Double-click the installer and follow the on-screen installation instructions.
4. MATLAB Runtime R2026a will automatically download and install if needed.
5. Once installation is complete, locate GaitScope in the Windows Start menu or installation folder.
6. Launch GaitScope and begin analyzing movement data.

### Windows Security Notice

Microsoft Defender SmartScreen may display a warning because GaitScope is a newly distributed application. Verify that the installer was downloaded from the official GaitScope repository and scan the file before proceeding.

No separate MATLAB Runtime download is normally required.

## macOS Download and Installation

### System Requirements

- Compatible macOS computer with an Apple Silicon processor (M-series chip)
- MATLAB Runtime R2026a (free)
- Internet connection for initial setup
- Sufficient storage space for MATLAB Runtime

### Installation Instructions

1. Download `GaitScope_v63_mac.zip` from the Assets section of the official release page.
2. Navigate to your Downloads folder and double-click the ZIP file to extract its contents.
3. Locate the extracted `GaitScope.app` application.
4. Install MATLAB Runtime R2026a for macOS (arm64) if it is not already installed.
5. Double-click `GaitScope.app` to launch the application.
6. Once the application opens, select your desired movement analysis workflow and begin importing data.

### Installing MATLAB Runtime on macOS

If MATLAB Runtime is not already installed on your computer:

1. Visit the official MathWorks MATLAB Runtime download page:

   [Download MATLAB Runtime](https://www.mathworks.com/products/compiler/matlab-runtime.html)

2. Locate release R2026a.
3. Select the macOS arm64 download.
4. Open the downloaded Runtime installer and follow the installation instructions.
5. Reopen GaitScope once installation is complete.

MATLAB Runtime is free and does not require a MATLAB license.

### macOS Security Notice

macOS may display a security warning if the application has not been notarized by Apple.

Before proceeding, verify that the application was downloaded directly from the official GaitScope GitHub repository. If you trust the verified application, macOS may provide an option to open it through System Settings → Privacy & Security.

Do not disable your computer's security settings.

### macOS Build Availability

**Please note:** The current macOS build expires on January 8, 2027. An updated build will be required to continue using the macOS application after this date.

## Repository Contents

| File | Description |
|---|---|
| GaitScope_Installer.exe | Windows desktop application installer |
| GaitScope_v63_mac.zip | Packaged macOS desktop application |
| Final_Gait_Lab_App_12_09_26_v63.mlapp | Final MATLAB App Designer source file |
| readme.txt | MATLAB Runtime and deployment requirements |

## Development Team

**University of Delaware — Biomedical Engineering Interdisciplinary Engineering Capstone**

**Team 204**

- Grace Greenplate
- Alex Brodhurst
- Megan Hartig
- Desiree Binns

**Faculty Advisor:** Dr. Ashutosh Khandha

**Industry Sponsor:** MathWorks

## Release Information

**Version:** 1.0

**Release Date:** December 9, 2026

**Developed using:** MATLAB R2026a

**Windows Build:** MATLAB R2026a Update 5
