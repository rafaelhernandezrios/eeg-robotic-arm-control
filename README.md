# VRehab · EEG-driven robotic arm control

Research prototype connecting a Lab Streaming Layer (LSL) stream to a Dobot arm through a Python desktop interface. A participant-specific logistic regression model produces binary predictions. A counter accumulates positive predictions and decreases on negative ones. Crossing the configured threshold can trigger a programmed movement.

## Run the interface

Use a desktop Python installation with Tk, a working liblsl runtime and the serial driver for your robot.

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell instead: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python gui-controlrobotwitheeg.py
```

## First session

1. Start the EEG stream. The GUI looks for `AURA_Power` and can fall back to an EEG-type stream. Verify the selected source, channel order and feature units before collecting training samples.
2. Connect the EEG source and follow **Start Training**. Keep the same source and feature layout during inference.
3. Inspect predictions and the counter before enabling movement. A threshold counts accumulated evidence in samples. Its timing depends on the incoming stream rate.
4. For a supervised hardware trial, check the serial port, clear the workspace and follow the robot manufacturer's operating procedure. **Test Robot Movement**, **Robot Home** and threshold crossings can move hardware. Keep an independent stop available.

## Reproducing an experiment

Record the commit, stream metadata, training protocol, threshold and robot configuration. Evaluate on separate sessions before interpreting performance. This prototype is intended for research and education.

| File | Role |
| --- | --- |
| [Desktop interface](gui-controlrobotwitheeg.py) | LSL acquisition, training, prediction counter and serial control |
| [Arduino example](eegwitharduino.py) | Legacy integration |
| [Dependencies](requirements.txt) | Python packages |
