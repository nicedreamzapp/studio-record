# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report them privately through GitHub: go to the **Security** tab of this repo and click **Report a vulnerability** ([direct link](https://github.com/nicedreamzapp/studio-record/security/advisories/new)). Only the maintainer sees the report.

Helpful details: what you found, how to reproduce it, which commit, and your Mac and macOS version.

I aim to reply within 3 days and to ship a fix or a clear plan within 30 days, depending on severity. You will be credited in the advisory unless you ask not to be.

## Supported versions

Fixes go into the latest version on `main`. Please update before reporting if you are on an older version.

## What matters most here

The parts where a mistake could hurt someone:

- the HTTP API in `_run_api` (`studio_record.py`), which listens on `127.0.0.1:17494` with no auth and can start a screen, webcam and mic recording
- the recordings saved to `~/Desktop/Screen Recordings/`, which hold whatever was on screen or in front of the camera
- the mic mute in `_mute_mic`, which sets the macOS input volume through AppleScript and must always restore it
- the ffmpeg commands started in `_start_screen_recording` and `_start_face_recording`
