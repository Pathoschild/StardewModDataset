← [README](README.md)

This doc summarizes changes to the dataset's structure, format, and scripts. See
[_versioning_ in the README](README.md#versioning) for more info.

## Upcoming release
- Improved `FetchMods` CLI:
  - Added retry logic when a mod site's export can't be fetched.
  - Added each export's last-updated date to the output.
  - Fixed remaining mod sites not fetched if one site failed.
- Improved `UpdateAggregates` CLI:
  - Added `--stats` argument to override whether the stats files are updated.

## 1.0.0
Released 31 October 2026.

- Initial version. Added dataset, indexes, stats, manual reference files, license, and docs.
