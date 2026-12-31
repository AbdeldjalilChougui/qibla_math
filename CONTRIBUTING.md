# Contributing to qibla_math

Bug reports, fixes and ideas are welcome.

## Reporting a bug

Open an issue with:

- the `qibla_math` and Dart (or Flutter) versions,
- the call and its arguments, the value you got and the value you expected,
- where the expected value comes from. Two qibla calculators can differ by a few
  tenths of a degree and both be right: see "Limitations" in the README.

You can move the coordinates a little if you don't want to share your location.

## Working on the code

```sh
dart pub get
dart format lib test tool example
dart analyze --fatal-infos
dart test
```

CI runs the same checks. The package supports Dart 3.5, but the `lints`
dev dependency needs 3.8, so you need Dart 3.8 or later to work on it.

### Numbers in tests

- An expected value needs a source that is not this package: a published
  table, GeographicLib, the NOAA test files, or a value you can derive by hand.
  Name it in a comment or in the README under "Data sources".
- `lib/src/wmm/wmm2025_coefficients.dart` is generated from
  `tool/data/WMM.COF`. Don't edit it: change
  `tool/generate_wmm_coefficients.dart` and run it again.

### Pull requests

- Keep one change per pull request, with a test that fails without it.
- Add a line to `CHANGELOG.md` under the next version.
- Document public members, and update the README when behaviour changes.
