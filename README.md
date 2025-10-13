# Key-Event Recorder — Documentation (for Research / Authorized Testing)

> ⚠️ **Legal & Ethical Notice**  
> This project is intended only for legitimate research, usability testing, defensive security exercises, or classroom demonstrations with explicit, documented consent from all participants and in compliance with applicable laws and organizational policies. Do not deploy this software on systems you do not own or manage, or without written permission from the device owner. The repository owner and maintainers are not responsible for misuse.

## (Overview)
This Python script captures keyboard events and writes logs to a local file and — optionally — to connected removable drives (USB). Key behaviors implemented in the provided code:
- Listens to keyboard events using `pynput`.
- Writes local UTF-8 logs to `C:\Users\<User>\Logs\keylog.txt`.
- Every 10 seconds the current collected buffer is flushed to the local log, and — if removable drives exist — appended to `<USB>:\logs\keylog.txt`.
- Attempts to read and record the current keyboard layout/locale.
- Records the active window title at time of logging.


## (Features)
- Timestamped logging of keystrokes and special keys.
- Records the active window title alongside captured data.
- Detects and marks keyboard language changes.
- Periodic flush mechanism (10-second timer) to persist buffered data.
- Optional backup of logs to removable drives.
## (Features-linux)
- **Raw EV_KEY Parsing:** No libs – struct.unpack on kernel events.
- **Shift/Symbol Handling:** Tracks uppercase, !@#$ etc.
- **Stealth Mode:** Daemonizes, silent dumps every 10-15s (jittered) to `./logs/keylog.txt`.
- **Full Mapping:** A-Z, numbers, basics (expandable).

## (Requirements - windows)
```bash
pip install pynput pywin32
```

## Prerequisites
- Linux (Kali/Deb): Access to `/dev/input` (run as sudo or add user to `input` group: `sudo usermod -aG input $USER && reboot`).
- Python 3.6+ (built-ins only).

## Setup & Run
1. Debug test: `sudo python3 klunix.py --debug` (watch hits, Ctrl+C to exit).
2. Stealth deploy: `sudo nohup python3 klunix.py > /dev/null 2>&1 &` (PID hunt with `ps aux | grep strong`).
3. Check haul: `cat logs/keylog.txt`

## License
MIT – Fork, hack, but stay ethical.

Built by [ALKANE]
