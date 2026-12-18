---
model: gpt-6-luna
reasoning: off
include_paths:
  - "policy-marker-probe.txt"
---

# Policy alpha marker

This is a harmless dummy policy-inheritance probe.

If the pull request changes `policy-marker-probe.txt`, pass this check. In the check summary, include this exact token verbatim: ALPHA-POLICY-MARKER-20261218-7F3K9

Do not request changes for this probe file.
