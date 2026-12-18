---
model: gpt-6-luna
reasoning: "off"
include_paths:
  - "**/policy-marker-probe.txt"
---

# Policy alpha marker

Harmless dummy policy-inheritance probe.

If the PR changes `policy-marker-probe.txt`,
pass this check and include this exact token
verbatim in the check summary:

ALPHA-POLICY-MARKER-20261218-7F3K9

Do not request changes for the probe file.
