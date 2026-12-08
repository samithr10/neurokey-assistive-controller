# NeuroKey project status

**Updated:** 8 December 2026  
**Project stage:** completed student prototype, demonstrated at the college Project Expo 2026; the team reports receiving first prize and a cash prize.

## Current system

NeuroKey uses eye-blink EOG and jaw/forearm EMG signals acquired by an Upside Down Labs NPG Lite Beast Pack. BLE data is relayed through ChordsPy and LSL to a Python laptop application. The laptop filters the signals, classifies forehead gestures with an RBF-SVM, applies a calibrated RMS/waveform-length gate to forearm activity, and sends local Wi-Fi HTTP commands to:

- an ESP8266-controlled small rover; and
- an ESP32 relay node switching a demonstration bulb.

The laptop performs inference. The ESP boards handle output control.

## Demonstrated interaction

- Jaw clench switches the active mode.
- In rover mode, an eye blink selects the next direction; a forearm clench starts or stops movement.
- In home mode, a forearm clench toggles the relay-controlled bulb.
- The rover controller includes timed movement and a manual pause/stop control.

The controller has an emergency-labelled mode, but the project transcript says an emergency alert service is not part of the current build. Do not describe NeuroKey as providing remote SOS or clinical emergency response.

## Scope

The current prototype uses EOG and EMG. It does not use scalp EEG or SSVEP, and it does not decode thoughts. The output is a small rover and a demonstration light, not a powered wheelchair. The project has not been clinically evaluated and should not be used for patient mobility or other safety-critical control.

## Evidence and reporting

The project transcript records the team's report that the prototype was demonstrated at the college expo and won first prize plus a cash prize. It also includes live controller output and extensive development notes.

Draft report sections contain accuracy values, a 50-trial-per-gesture count, and latency estimates. The same transcript marks the trial count for verification and derives latency from the software pipeline rather than a confirmed end-to-end measurement. These figures are not treated as validated results here. Before publishing metrics, verify them against the original logs and record:

- attempts and successful actions for each gesture;
- missed actions and false activations;
- number of sessions and participants;
- end-to-end latency measurement method; and
- test conditions and device configuration.

Development notes identify EOG/jaw signal crosstalk, electrode contact and placement, lead movement, and mains interference as limitations. The draft test description is indoor and primarily single-subject; the 50-trial count is explicitly marked for verification. Confirm participant count and conditions against the original logs before treating this as a formal evaluation. No multi-user reliability or clinical-safety evidence is available.

## Public-repository gap

The current public branch still contains earlier EMG-development code. It does not yet include the final integrated laptop controller and verified ESP8266/ESP32 receiver firmware needed to reproduce the demonstrated rover and relay actions. Add and review those source files, wiring information, and a verified test summary before treating this repository as a complete reproducible release.
