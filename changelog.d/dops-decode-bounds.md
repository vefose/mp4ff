### Fixed

- `DecodeDops` and `DecodeDopsSR` validate that the `dOps` box payload length matches the expected
  fixed header and optional channel mapping table size instead of over-reading into adjacent boxes
