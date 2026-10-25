# Contributing

Thanks for taking a look. The whole app is one file, `studio_record.py`, so most changes are easy
to find, and a bug report from your Mac is useful even if you never send code.

## Reporting a problem

Open an [issue](https://github.com/nicedreamzapp/studio-record/issues/new/choose). The things that
make it quick to fix:

- your Mac (chip) and macOS version, and your Python version
- the mode (screen, face or screen_face) and whether you started it from the window or the API
- the `curl` command you sent and what came back, if you used the API
- your camera and mic, and the terminal output when it went wrong

## Running it locally

```bash
git clone https://github.com/nicedreamzapp/studio-record
cd studio-record
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install pyobjc-framework-Vision
mkdir -p ~/Desktop/Screen\ Recordings/backgrounds
cp backgrounds/* ~/Desktop/Screen\ Recordings/backgrounds/
.venv/bin/python studio_record.py
```

You also need ffmpeg at `/opt/homebrew/bin/ffmpeg` (`brew install ffmpeg`), and Camera,
Microphone and Screen Recording permission for your terminal.

## Tests

There are no automated tests. Before sending a change, record a short clip in each mode you
touched, once from the window and once through the API (`curl -X POST
"http://127.0.0.1:17494/start?mode=screen"`, then `/stop`), and check that the sound lines up with
the picture.

## Pull requests

Small and focused is easiest to review. For big changes, open an issue first so we can talk it
through. Say which Mac and which modes you tested.

Everyone taking part is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).
