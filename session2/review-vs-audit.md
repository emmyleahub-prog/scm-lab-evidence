# Code review versus configuration audit



A code review is a peer check of one proposed change, done continuously during development. For example, in pull request #2 I checked that only session2/traceability-note.md was changed, that the commit referenced Issue #1 and that all required fields were present, then left review comments before merging. A formal configuration audit is a planned, independent verification usually done before a release or baseline: the Functional Configuration Audit (FCA) checks that the product meets its requirements, while the Physical Configuration Audit (PCA) checks that what was built matches its documentation.

