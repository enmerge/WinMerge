<div align="center">



# ❖ WinMerge — Enhanced & Fixed Edition ❖

**Open Source Visual File Comparison, Folder Diff, and Code Merging Tool for Windows 10 & Windows 11.**

*A high-performance, bug-fixed, and community-patched fork of the classic WinMerge differencing utility.*



</div>

---

## 🔍 Overview & Purpose

**WinMerge (Fixed & Enhanced Edition)** is a lightweight, fast, and free **open-source diff and merge software** built for Windows. Designed for software developers, system administrators, QA engineers, and technical writers, it provides an intuitive visual interface to compare text files, source code, binary files, spreadsheets, images, and entire directory trees.

This patched edition resolves legacy bugs, eliminates memory leaks, improves Unicode and UTF-8 encoding detection, and delivers smoother rendering on modern high-DPI displays.

---

## ✨ Key Fixes & Enhancements in This Build

### 🐞 Critical Bug Fixes & Stability
* **Memory Management:** Fixed memory leaks and unexpected crashes when comparing massive directory structures or large binary files.
* **Character Encoding & Unicode:** Improved automatic detection for `UTF-8` (with and without BOM), `UTF-16`, `ANSI`, and `Windows-1251` text files.
* **Recursive Folder Filters:** Resolved edge-case bugs in regex file masks and exclusion rules during deep subfolder scanning.
* **File Locking Issues:** Fixed file handle locks preventing external editors or Git clients from saving files opened in WinMerge.

### ⚡ Performance & Speed Optimizations
* **Fast UI Rendering:** Accelerated line-by-line scrolling and syntax redrawing for source code files exceeding 100,000 lines.
* **Tabular & Image Diff Engine:** Faster parsing for large `CSV` / `TSV` datasets and pixel-level image comparison.

### 🎨 Interface & Usability Improvements
* **Modern Dark Mode & Themes:** Refined color schemes with higher contrast for inline character differences and active merge blocks.
* **Streamlined Navigation:** Improved keyboard shortcuts, toolbar responsiveness, and multi-pane synchronization.

---

## 🚀 Core Features of WinMerge

WinMerge serves as a complete **visual diff viewer and three-way merge tool**:

* **📄 2-Way & 3-Way File Comparison:** Compare two or three text files side-by-side with clear line-level and inline word/character difference highlighting.
* **📁 Advanced Folder Diff & Sync:** Analyze and synchronize entire directories. Quickly identify identical, modified, unique, or missing files using powerful wildcard and regular expression filters.
* **🔀 Interactive Code Merging:** Merge changes selectively between left, middle, and right panes with a single click or keyboard shortcut.
* **💻 Built-in Syntax Highlighting:** Native syntax coloring for `C++`, `C#`, `Python`, `JavaScript`, `TypeScript`, `HTML`, `CSS`, `XML`, `JSON`, `SQL`, `Batch`, `PowerShell`, and dozens of other formats.
* **📊 CSV, TSV, Image & Webpage Diff:** Dedicated comparison engines for structured tables, raster images (`PNG`, `JPG`, `BMP`, `WEBP`), and rendered web pages.
* **🩹 Patch File Generator:** Create and apply standard `Normal`, `Context`, and `Unified` diff patches for version control workflows.
* **⚙️ Flexible Ignore Rules:** Ignore whitespace changes, blank lines, case sensitivity, line endings (`CRLF` vs `LF`), or custom regex patterns.
* **🖱️ Windows Explorer Context Menu:** Right-click any files or folders directly in Windows File Explorer to launch an instant comparison.
* **📦 Archive Comparison (7-Zip Integration):** Inspect and compare contents inside `.zip`, `.7z`, `.rar`, `.tar`, and `.gz` archives without manual extraction.

---

## 📂 Repository Architecture

The codebase follows a clean, modular C++ / MFC structure compatible with standard Visual Studio toolchains:

```text
WinMerge/
├── 📂 Src/                  # Core C++ / Win32 / MFC application source code
├── 📂 ArchiveSupport/       # Merge7z integration libraries for archive diffing
├── 📂 ColorSchemes/         # Built-in Light & Dark editor color themes
├── 📂 Docs/                 # User manual, release notes, and developer guides
├── 📂 Externals/            # Third-party libraries (PCRE, Expat, Scintilla, etc.)
├── 📂 Filters/              # Predefined file and folder filter templates (.flt)
├── 📂 Installer/            # Inno Setup scripts for building Windows installers
├── 📂 Plugins/              # Runtime DLL and script plugins for custom processing
├── 📂 ShellExtension/       # Windows Explorer right-click shell extension
├── 📂 Testing/              # Automated unit tests (Google Test) and sample files
├── 📂 Tools/Scripts/        # Build automation and code formatting utilities
└── 📂 Translations/         # Multi-language localization files (.po)
```

---

## 🛠️ How to Build from Source

### 📋 System & Tool Requirements
* **IDE & Compiler:** Visual Studio 2022 or newer (`MSVC v143+` toolset, `Visual C++ MFC and ATL`, `Windows 10/11 SDK`).
* **Build Utilities:** `Git`, `Python 3`, `7-Zip`, `Inno Setup 6`, `Pandoc`, and `MSYS2` (`po4a`, `diffutils`).

### ⚙️ Compilation Steps
Open **Developer Command Prompt for VS** and run the following commands:

```cmd
:: Step 1: Clone the repository with submodules
git clone --recurse-submodules <your-repository-clone-url>

:: Step 2: Download external dependencies and help files
DownloadDeps.cmd

:: Step 3: Build the release binaries (supports x64, x86, ARM64)
BuildAll.cmd x64
```

> **Output Location:** Compiled executables (`WinMergeU.exe`) are generated inside the `Build\X64\Release\` directory.

---

## 🏷️ Keywords & Use Cases

`WinMerge` • `File Comparison Tool` • `Folder Diff Software` • `3-Way Merge Tool` • `Visual Diff Viewer` • `Source Code Diff` • `CSV Diff` • `Image Comparison` • `Windows Diff Utility` • `Open Source Merge Tool` • `Git Diff Tool` • `Patch Generator` • `C++ MFC Application`

---

## 📜 License & Credits

* **License:** Distributed under the **GNU General Public License v2.0 (GPL-2.0)**. See `LICENSE.md` in the root directory for full legal terms.
* **Acknowledgments:** Based on the original open-source WinMerge project developed by the WinMerge community since 2000.
