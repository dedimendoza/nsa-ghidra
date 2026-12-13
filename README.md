<h1 align="center">Nsa Ghidra - Software Reverse Engineering Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat" alt="Version 2026"></p>

<p align="center"><i>Nsa Ghidra - disassembler, decompiler, binary analysis, version tracking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nsa Ghidra on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Quick Setup for Windows</h2>
​
<p align="center">
  <a href="https://dedimendoza.github.io/nsa-ghidra/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nsa Ghidra

Nsa Ghidra is a reverse engineering framework developed by the National Security Agency, distributed by the Ghidra project. It disassembles binaries, decompiles machine code to C-like source, and supports collaborative analysis through a shared project server.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core x86-64 | Eight-core x86-64 |
| RAM | 4 GB | 16 GB |
| Network | Not required for local analysis | Gigabit LAN for shared Ghidra Server |
| Storage | 2 GB free | 10 GB free SSD |
| Java | JDK 17 (64-bit) | JDK 21 (64-bit) |

## Recipes

### Recipe 1: Import a PE binary and run auto-analysis

Load a Windows executable so Ghidra builds functions and cross-references.

1. Choose File > Import File and select the `.exe` or `.dll`.
2. Accept the detected PE format in the Import dialog and click OK.
3. Double-click the new program in the Project tree to open CodeBrowser.
4. Keep the default analyzers and click Analyze.

**Gotcha:** Cancelling analysis midway leaves gaps in function definitions that only a re-run of Analysis > Auto Analyze will fix.

### Recipe 2: Decompile a function to pseudo-C

Turn a selected function into readable C-like source in the Decompiler window.

1. Open the function in the Listing view.
2. Press Ctrl+E or choose Window > Decompiler.
3. Click inside the Decompiler pane and edit variable names inline.
4. Right-click a variable and pick Rename Variable to persist the change.

**Gotcha:** Decompiler output depends on correct function signatures, so apply a library signature before trusting parameter types.

### Recipe 3: Create a shared project on the Ghidra Server

Publish a project so a team can work on the same binary simultaneously.
​
1. Start the Ghidra Server and create a repository from its admin console.
2. In Ghidra, choose File > New Project and select Shared Project.
3. Enter the server host, port 13100, and your credentials.
4. Import the binary and use File > Check In to commit it.

**Gotcha:** Files stay checked out exclusively, so teammates cannot edit until you check the file back in.

### Recipe 4: Set up version tracking between two binaries

Match functions across an old and new build to spot changed code.

1. Open the newer program and choose Tools > Version Tracking.
2. Create a new session and add the older program as a source.
3. Run the available correlators from the Correlators panel.
4. Review matches in the Matches table and accept or reject them.

**Gotcha:** Stripped binaries produce weak symbol matches, so rely on the function and data correlators instead.
​
### Recipe 5: Apply a data type archive to a stripped binary

Import standard Windows types so decompiled signatures become meaningful.

1. Open Window > Data Type Manager.
2. Click the arrow next to the open program and choose Add Data Type Archive.
3. Select `windows_vs12_64.gdt` or the matching archive.
4. Right-click the archive and choose Apply Function Data Types.

**Gotcha:** Applying a 32-bit archive to a 64-bit binary corrupts pointer widths, so match the archive to the target architecture.

### Recipe 6: Export decompiled source for a code review

Save pseudo-C for a range of functions to share outside Ghidra.

1. Select the functions in the Symbol Tree.
2. Choose File > Export Program and pick the C source format.
3. Set the output range to the selected functions.
4. Save the `.c` file to your review folder.

**Gotcha:** The exported C is not compilable and reference comments may point to undefined types unless archives are applied first.

## FAQ

### Can Ghidra open firmware and raw binary images?

Yes. Use File > Import File and select Raw Binary, then specify the base address and processor language manually.

### How do I connect Ghidra to a remote Ghidra Server over TLS?

Configure the server's keystore and enable SSL in the server properties, then enter the `ghidraS` protocol and port in the Shared Project dialog.

### Does Ghidra support scripting in Python?

Yes. The built-in Jython interpreter runs Python 2.7 scripts from the Script Manager, and GhidraScript also accepts Java.
​
### Why does analysis stall on large binaries?

The default max memory in the launch properties is often too low, so raise the JVM heap in `support/analyzeHeadless` or the GUI launcher settings.

## Notes

Ghidra is a trademark of the National Security Agency and is distributed under the Apache 2.0 license by the Ghidra project. Windows is a trademark of Microsoft Corporation. This page is an informational download reference.

<!-- m:457a077b2e -->

