# NeuroKey

**Hands-free biosignal control for a small rover and a home-appliance demonstrator**

NeuroKey is a completed student prototype that uses eye-blink and muscle signals to control a small rover and a relay-switched light. It was presented at the college Project Expo 2026, where the team received first prize and a cash prize.

The prototype acquires electrooculography (EOG) from eye blinks and electromyography (EMG) from jaw and forearm muscles using an Upside Down Labs NPG Lite Beast Pack. A laptop processes the BLE signal stream in Python and sends commands over local Wi-Fi to an ESP8266 rover and an ESP32 relay node.

NeuroKey is a student research prototype, not a medical product. It does not decode scalp EEG or SSVEP, and it has not been validated for a powered wheelchair or use with people with disabilities.

## How the system works

1. Gel electrodes capture EOG and EMG signals through the NPG Lite Beast Pack.
2. The board streams data over Bluetooth Low Energy. ChordsPy publishes the stream to Lab Streaming Layer (LSL) on the laptop.
3. Python performs signal filtering and gesture detection on the laptop. The forehead channel uses a trained RBF-SVM classifier; the forearm channel uses a calibrated RMS and waveform-length gate. The controller also uses short analysis windows, hold-streak checks, and a pause control.
4. The laptop sends local HTTP commands over Wi-Fi to the output devices.
5. The ESP8266 rover responds to movement commands. The ESP32 relay node switches a 9 W demonstration bulb.

**The machine-learning inference runs on the laptop, not on the ESP boards.** The ESP boards handle the physical outputs.

## Demonstrated controls

| Input | Rover mode | Home mode |
|---|---|---|
| Jaw clench | Switches the active mode | Switches the active mode |
| Eye blink | Selects the next rover direction | Disabled |
| Forearm clench | Starts or stops the rover | Toggles the relay-controlled bulb |

The rover controller includes timed movement and a keyboard pause/stop control. The software also has an emergency-labelled mode, but a remote emergency-alert service is not part of the demonstrated build.

## Hardware and software

- **Biosignal acquisition:** NPG Lite Beast Pack and gel electrodes
- **Signals:** eye-blink EOG, jaw EMG, and forearm surface EMG
- **Streaming:** BLE, ChordsPy, and LSL
- **Signal processing:** Python, NumPy, and SciPy; notch filtering for mains interference and band-pass filtering for the signal channels
- **Gesture logic:** scikit-learn RBF-SVM for forehead gestures; calibrated RMS and waveform-length thresholds for forearm contractions
- **Output devices:** ESP8266 NodeMCU rover with motor driver; ESP32 relay node and demonstration bulb
- **Control link:** local Wi-Fi and HTTP

## Validation and limits

The prototype was demonstrated as a rover and home-load controller. The draft test description in the project transcript is indoor and primarily single-subject; verify the participant count and conditions against original logs before treating it as a formal evaluation. This does not establish clinical suitability, multi-user reliability, or safe operation of a powered wheelchair.

The Gemini project transcript contains draft accuracy and latency figures, but also marks trial counts and timing for verification. Those figures are not reported here as measured results. Publish quantitative results only after checking the original session logs and confirming the number of attempts, successful actions, missed actions, false activations, and timing method.

Observed development challenges included signal crosstalk between forehead EOG and jaw EMG, electrode placement and contact changes, lead movement, and 50 Hz mains noise. The prototype should not be described as clinical-grade, artifact-proof, or ready for patient use.

## Repository status

This documentation reflects the completed demonstration described by the project team. The current public repository still contains earlier EMG-development code and does not yet include the final integrated laptop controller and verified ESP8266/ESP32 receiver sketches needed to reproduce the full demonstration. Those source files and a final test summary should be added before describing this repository as a complete reproducible release.

- `docs/` — project notes and status
- `firmware/` — current firmware documentation
- `hardware/` — hardware notes
- `software/` — laptop-side signal-processing experiments
- `signal-processing/` — analysis tools and notes
- `results/` — aggregate analysis; raw physiological recordings are not included
- `media/` — prototype and experiment photographs

## Credits

- **Upside Down Labs** for the NPG Lite hardware and Chords tools: [NPG Lite documentation](https://docs.upsidedownlabs.tech/hardware/bioamp/neuro-play-ground-lite/index.html) and [Chords-Python](https://github.com/upsidedownlabs/Chords-Python).
- **NeuroKey team:** Samith R, Nithin Patel GB, Rajmohan R A, and Suhas R M.
- **Institution:** East Point College of Engineering and Technology, Bengaluru.
