# ESMT SDK Development Suite

`ESMT_Development_Suite_v1.1.exe` is the Windows installer of the ESMT SDK
Development Suite 1.1: Eclipse, the Arm GNU Toolchain, make, OpenOCD,
WISEDownloader and WISE Project Creator for WISE SDK firmware. The bundled
tools, installing and upgrading are described in the
[repo README](../README.md).

The installer is stored with Git LFS: download it from GitHub, or install
[Git LFS](https://git-lfs.com) before cloning.

## Versions

| Version | For | Changes |
|---|---|---|
| 1.1 | WISE SDK V4.15 and later | WISEDownloader 1.3.0 (Intel HEX files, Boot Config page with the Secure Boot Key, chip erase without disconnecting, flash map); WISE Project Creator 0.9.1 and its Eclipse plug-in (File > New > WISE Project); installs to `C:\esmt\DevSuite` and later versions upgrade it in place, keeping `workspace\`; sets `ESMT_DEV_SUITE`; sets the Eclipse global build tools and Arm toolchain paths |
| 1.0 | WISE SDK V4.14 and older | SDCC 4.2.6 and the eclipsesdcc plug-in; WispFWTool; flash programmers in `Programming_Tool\`; installs to `C:\esmt\Development_Suite\v1.0` |

Only the latest installer is kept here. Development Suite 1.1 does not change
a 1.0 install, so a 1.0 already installed for older WISE SDK projects can stay.
