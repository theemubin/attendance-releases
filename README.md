# Attendance app: downloads

Only the Android app for NavGurukul attendance, no source code. Each student release is a GitHub release here with
two files:

- `attendance.apk`: the app.
- `version.json`: `{"versionCode", "versionName", "notes", "apk"}`. The app reads
  `https://github.com/theemubin/attendance-releases/releases/latest/download/version.json` when it opens, and offers
  "Update ready" when there is a newer version.

Newest app: https://github.com/theemubin/attendance-releases/releases/latest/download/attendance.apk

Releases are made by the "Student release" workflow in the attendance app's own repository. Every version is kept.
