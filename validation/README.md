# Validation

This directory contains checks for consistency within Strata content.

Validation does not create authority or replace human review.

## Initial manual validation

Before using a pinned Strata distribution:

1. Confirm the adopting project declares an exact Strata version and immutable commit.
2. Confirm the agent can read the Constitution and `standards/CORE.md` from that pinned source.
3. Compare the copies of Constitution §5 and §6.1 in `skills/BASE-INSTRUCTIONS.md` with the corresponding complete sections in the pinned Constitution. The text must match exactly.
4. Confirm every requirement record contains all required metadata fields.
5. Confirm every requirement ID referenced by a skill exists in the pinned standards.
6. Confirm the requirement severity and wording are consistent wherever referenced.

A mismatch in constitutional text, an unavailable pinned source, or a missing referenced requirement must be treated as a validation failure. Do not claim Strata compliance until corrected.

Automated validation may be added when repeated adoption or maintenance work justifies it.
