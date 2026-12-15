# ESMT tools

Development tools for the ESMT ER8130A/ER8131A Sub-1GHz radio SoC and the
[WISE SDK](https://github.com/EliteSemiconductor/wise_sdk).

| Path | Content |
|---|---|
| `esmt_dev_suite/ESMT_Development_Suite_v1.1.exe` | ESMT SDK Development Suite 1.1, Windows installer (about 550 MB) |

## ESMT SDK Development Suite 1.1

One installer with everything needed to build, flash and debug WISE SDK
firmware on Windows:

| Tool | Version |
|---|---|
| Eclipse IDE for Embedded C/C++ Developers | 2025-12 |
| Eclipse Temurin JRE | 25.0.2 |
| Arm GNU Toolchain (arm-none-eabi) | 13.3.Rel1 |
| GNU MCU Eclipse Windows Build Tools (make) | 2.12 |
| xPack OpenOCD | 0.12.0-2 |
| WISEDownloader (flash programmer) | 1.3.0 |
| WISE Project Creator and its Eclipse plug-in | 0.9.1 / 1.0.0 |
| SDCC (mcs51/stm8) and the eclipsesdcc plug-in | 4.2.6 / 1.0.0 |
| WispFWTool | 1.0 |

### Install

1. Download `esmt_dev_suite/ESMT_Development_Suite_v1.1.exe` (on GitHub:
   open the file and click the download button).
2. Run it. The default install folder is `C:\esmt\DevSuite`.
3. Start Eclipse from the Start menu: **ESMT > DevSuite**.

The installer:

- sets the user environment variable `ESMT_DEV_SUITE` to the install folder.
  The WISE SDK projects (Eclipse, Keil MDK, CMake) and WISE Project Creator
  find the toolchain at `%ESMT_DEV_SUITE%\tools\toolchain\gcc\bin`;
- sets the Eclipse global build tools and Arm toolchain paths
  (Window > Preferences > MCU), so Eclipse finds `make` and
  `arm-none-eabi-gcc` however it is started.

### Install folder

| Folder | Content |
|---|---|
| `eclipse\` | Eclipse, with the WISE Project Creator plug-in in `dropins\` |
| `workspace\` | default Eclipse workspace |
| `tools\toolchain\` | Arm GCC (`gcc\`) and SDCC (`sdcc\`) |
| `tools\build_tools\`, `tools\openocd\` | make, OpenOCD |
| `tools\WISEProjectCreator\` | WISE Project Creator |
| `Programming_Tool\` | WISEDownloader, WispFWTool |

### WISE SDK versions

- WISE SDK V4.15 and later: use Development Suite 1.1. WISE Project Creator
  (Eclipse: File > New > WISE Project) creates application projects from these
  releases only.
- WISE SDK V4.14 and older: their project files point to the 1.0 install
  folder `C:\esmt\Development_Suite\v1.0`. Development Suite 1.1 does not touch
  a 1.0 install, so both can be installed side by side.

### Upgrade

A later version installs over 1.1 in the same folder and keeps `workspace\`.
`eclipse\` is replaced by a clean copy, so Eclipse add-ons you installed
yourself must be installed again.

## Release notes

```text
ESMT SDK Development Suite Release Notes

================================================================================
Version: 1.1
Release Date: December 14, 2026
Installer: ESMT_Development_Suite_v1.1.exe

1. Overview
    ESMT SDK Development Suite is a Windows installer with the IDE, toolchains
    and programming tools for ESMT ER8130A/ER8131A (WISE SDK) firmware
    development.

2. Tools Version
    - eclipse-embedcpp-2025-12-R-win32-x86_64
    - OpenJDK25U-jre_x64_windows_hotspot_25.0.2_10
    - GNU MCU Eclipse Windows Build Tools (2.12-20190422-1053)
    - arm-gnu-toolchain-13.3.rel1-mingw-w64-i686-arm-none-eabi
    - xpack-openocd-0.12.0-2
    - WISEDownloader v1.3.0
    - WISE Project Creator 0.9.1
    - WISE Project Creator Eclipse plug-in 1.0.0
    - SDCC 4.2.6 (mcs51/stm8)
    - eclipsesdcc plug-in 1.0.0
    - WispFWTool v1.0

3. New Features
    - Added WISE Project Creator 0.9.1 (tools\WISEProjectCreator\). It creates
      WISE SDK application projects (Eclipse, Keil MDK, CMake + Ninja, VS Code)
      from a WISE SDK release built on wise_core_v3 (V4.15 and later); it does
      not open WISE SDK V4.14 or older.
    - Added the WISE Project Creator Eclipse plug-in (eclipse\dropins\):
      File > New > WISE Project opens the tool and imports the projects it
      creates into the workspace.

4. Major Changes
    - Updated WISEDownloader to v1.3.0 (Programming_Tool\): Intel HEX files,
      a Boot Config page with the Secure Boot Key, chip erase without
      disconnecting, and a flash map.
    - Installs to C:\esmt\DevSuite (no version folder). Later versions
      upgrade this install in place and keep workspace\. An upgrade installs
      a clean eclipse\: Eclipse add-ons you installed yourself must be
      installed again.
    - Sets the user environment variable ESMT_DEV_SUITE to the install folder.
      WISE SDK projects find the toolchain at
      %ESMT_DEV_SUITE%\tools\toolchain\gcc\bin.

5. Bug Fixes
    - Eclipse started other than through the ESMT DevSuite shortcut failed
      with "Program "make" not found in PATH". The installer now sets the
      Eclipse global build tools and Arm toolchain paths
      (Window > Preferences > MCU) to tools\build_tools\bin and
      tools\toolchain\gcc\bin, so Eclipse finds make and arm-none-eabi-gcc
      however it is started.

6. Compatibility
    - Use v1.1 for WISE SDK V4.15 and later.
    - v1.0 (C:\esmt\Development_Suite\v1.0) is a separate install that v1.1
      does not touch. Keep it for projects of WISE SDK V4.14 and older, whose
      project files point to its folder.
```

## Downloading with git

The installer is stored with Git LFS. Install [Git LFS](https://git-lfs.com)
before cloning, or run `git lfs pull` in an existing clone; without it the
`.exe` is only a small pointer file.
