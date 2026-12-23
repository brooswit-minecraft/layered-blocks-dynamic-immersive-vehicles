bump: patch

### Fixed
- Driven-wheel acceptance GameTest (paired runtime only): each prepared destination pocket is now
  sealed with obsidian instead of stone. Stone has a layered form, so a wheel on a sealing block
  could erode stone into the pocket before the prepared dirt moved, leaving the dirt no valid
  direction and failing the test depending on where the vehicle settled. The conservation check
  is unchanged; mod code, dependency pins and config are unchanged.
