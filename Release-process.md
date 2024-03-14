Check list for new release tagging:

1. Create release branch
1. Copy current sheet to new WIP
1. Sanitize current sheet to be tagged
1. Rename current sheet to version with focus indication
1. Add to-be release number and link to cell in Summary
1. Add sheet to release branch
   1. Export sheet to human readable and add to branch
   1. Export AppScript files and add to branch
   1. Review branch and fix up any sheet errors
   1. Repeat until no changes
   1. Export xlsx version of the sheet
   1. Rename xlsx to `VMW_to_AVGO_ESPP_and_RSU.xlsx`
1. Create Excel compatible version
   1. Upload Excel compatible version to OneDrive and share
1. Update README [release status section](https://github.com/hickeng/financial?tab=readme-ov-file#release-status) with the new release
   1. Update both G-suite and Office links
   1. This has an embedded link to the shared sheet in the Getting Started step 3
1. Update [Install](https://github.com/hickeng/financial/blob/main/install.md#install) with any changes
1. Merge the branch
1. Create a [new release](https://github.com/hickeng/financial/releases/new)
   1. Add link to the specific shared sheet version in the Release description
      1. G-suite
      1. Office365
   1. Rename xlsx version to `VMW_to_AVGO_ESPP_and_RSU-v0.0.0-github.xlsx` adjusting version appropriately
   1. Add xlsx as Asset to the release
   1. Add a `- for excel` variant to the release
   1. Ensure fixed issues and PRs are associated with the release (track down specifics as to what this needs)
   1. Check the `pre-release` box
   1. Release
   1. Update `latest` tag
1. Update old shared sheets with link to latest and date of change.
1. Create branch for next release if not already present and switch to it