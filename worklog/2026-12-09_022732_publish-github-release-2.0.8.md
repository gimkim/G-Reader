# Publish Fast Reader/Viewer 2.0.8

- Published the fix for progressive JPEG color corruption as GitHub Latest.
  Source commit and annotated tag target are `0cd00b7c97a7f465720d9cbd617eacd642457648`.
- The release includes the nvJPEG GPU hybrid decode path and preview cache key
  revisions from the December 8 fix. App version, assembly version and file
  version were bumped together to 2.0.8, 2.0.8.0 and 2.0.8.0 respectively.
- Release build passed with zero warnings and errors. Normal publish, isolated
  runtime ZIP and single-file EXE publishes, and Store MSIX creation passed.
- Verified EXE and DLL product versions include the exact release source SHA.
  The ZIP has 33 entries, the app and license notices, and no debug symbols.
  MSIX identity, publisher, version, architecture and executable matched.
- All 108 GPU color checks passed again using the published local DLL and
  nine actual JPEGs. Tested direct, staged and GPU texture outputs with
  preview and final filters. Foreground thumbnail UI was not exercised.
- Verified remote tag, release notes, and all four file sizes and SHA-256
  digests before publishing, then checked the published Latest endpoint.
  The MSIX is unsigned for Store submission.

| Asset | Bytes | SHA-256 |
| --- | ---: | --- |
| Fast.Reader.Viewer.exe | 66933271 | 0c07c01d20a906059b6d77984e165f450e3b9247030130ee05fb6decca136d9e |
| Fast-Reader-Viewer-2.0.8-win-x64.zip | 25479039 | b2ef639fda4a9f1f508ef448c0612afe242d74139fdd9a7031b68b3770a9055c |
| FastReaderViewer_2.0.8.0_x64.msix | 95309828 | 76cf496cd7b62f87e02ecaeb6ec94a499f01374e7f1b7958389c2daac5c59edd |
| SHA256SUMS-2.0.8.txt | 292 | abe3142ffab75d84f0e8ff2e23cd93afdd49b88ba1b1cbb360aeeb295e80846c |

[GitHub Release v2.0.8](https://github.com/gimkim/G-Reader/releases/tag/v2.0.8)
