# Operating Modes

Six SRD operating modes are available from the GUI and shown in Figure19(A).

- Off Mode: simply places the SRD in a quiescent mode whereby no stimulation, recording, or wireless outbound data transmissions are occurring. Several of the PSoC components are also switched to a low power operating state to conserve energy.
- Automatic Mode: an “autonomous” mode that stimulates and records on a user programmed schedule. All signals are buffered on-chip and then sent to the PC. Once set, the SRD runs in a loop until manually stopped by the user. The user can set an active (T1) and sleep period (T2) where the SRD is either actively stimulating/recording or sleeping until the next period of activity. These timing parameters are discussed in the Timing Settings section below.
- Continuous Mode: samples signals from the amplifiers and immediately sends signal data to the PC for viewing in a streaming fashion. This mode is limited to a single channel.
- External Stimulation Mode: used to trigger the SRD’s stimulation function using an external source. By default, the on-board IR sensor is used as the trigger input source, but any of the auxiliary inputs could be programmed for trigger inputs within the firmware. Once an IR pulse is detected the SRD stimulates the tissue with a single stimulation event according to the stimulation settings defined in the GUI. Stimulation frequency and delay are irrelevant for this mode.
External Recording Mode: used to trigger the SRD to record a single trace via an external source. Again, the default trigger input source is the on-board IR sensor.
- Look-Ahead External Mode: continually buffers signals from the amplifiers and only sends signal data to the PC when an external trigger is detected. The buffering feature allows the SRD to capture pre-event and post-event signals without the need to know when the external trigger/event will occur. This mode could be useful in behavioral experiments where the animal triggers the external event.  

See Timing page for info about T1-10 timing parameters.
