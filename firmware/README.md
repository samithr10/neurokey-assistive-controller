# Embedded output nodes

## Demonstrated configuration

The completed NeuroKey demonstration described by the project team used:

- an ESP8266 NodeMCU as the Wi-Fi controller for a small rover; and
- an ESP32 relay node to switch a demonstration bulb.

The laptop-side controller sent local HTTP commands over Wi-Fi. Biosignal processing and gesture inference ran on the laptop; they did not run on either ESP board.

## Repository status

The current public repository does not yet contain the final integrated receiver sketches needed to reproduce the rover and relay demonstration. The existing laptop script and this status file describe earlier development stages. Do not treat the current repository snapshot as the complete embedded implementation.

Before claiming a reproducible release, add the exact ESP8266 and ESP32 sketches, board and module details, wiring diagrams, and a test note that identifies which commands were physically verified.

## Scope and safety

This is an academic prototype. It controls a small rover and a demonstration relay load; it is not a wheelchair controller and must not be used with an occupied mobility device. The emergency-labelled controller mode is not a remote emergency-alert service.

The relay demonstration involved a mains-powered bulb. Any reproduction must use correctly rated, enclosed hardware and qualified supervision. Do not infer electrical safety from successful wireless communication.
