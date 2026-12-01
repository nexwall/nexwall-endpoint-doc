---
title: Test the malware scanner
description: Create a harmless file that the scanner reports, to check that rules and policy reach a computer.
---

# Test the malware scanner

The rule set contains a rule named `NX_SelfTest_Marker` that matches a fixed, harmless text. Use it instead of antivirus test files,
which other security products delete at once.

1. Set **Malware signatures (YARA)** to **monitor** for a test computer (or leave the recommended policy).
2. Wait until the computer's health page shows the rule set version.
3. On the computer, create a script that contains the text `NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4`:
   - Linux: `echo 'echo NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4' > /tmp/selftest.sh`
   - Windows (PowerShell): `Set-Content C:\Users\Public\selftest.ps1 'echo NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4'`
4. Within about ten minutes an alert **File matches a known malware signature** appears for the computer, naming
   `NX_SelfTest_Marker`.
5. In **enforce** mode the file is moved to quarantine as well. Restore or delete it from the console.

If nothing appears, see [KBA-E015](../kba/kba-e015.md).
