# Mixed Audio Signals

A single-transistor analog audio mixer project that combines multiple AC audio input signals into one output. The design uses a PN2222A NPN bipolar junction transistor, coupling capacitors and a resistive input network, with circuit simulation in LTspice and Proteus and a breadboard demonstration.

![Original circuit diagram](images/circuit-diagram.jpeg)

## Project objectives

- Combine different input signals at a shared summing node.
- Use AC coupling to block DC offsets and resistors to isolate the input sources.
- Study transistor bias, signal amplification and supply decoupling.
- Compare circuit simulation and physical implementation.

## Components

| Component | Reported specification |
|---|---|
| Transistor | PN2222A NPN BJT |
| DC supply | Nominal 12 V |
| Input coupling capacitors | Three 0.1 µF |
| Input summing resistors | Three 4.7 kΩ |
| Bias resistor | Original 2.2 MΩ; reported hardware revision 220 kΩ |
| Collector resistor | 3.9 kΩ in the report |
| Base shunt capacitor | 470 pF |
| Output coupling capacitor | 0.22 µF |
| Supply decoupling | 100 µF (16 V); reported revision adds 0.1 µF in parallel |
| Other components | Breadboard, audio jacks/cables, connecting wires and speaker |

![PN2222A pin diagram from the report](images/pn2222a-pin-diagram.jpeg)

Confirm the actual transistor package pinout and component values before assembling the circuit.

## Working principle

Each AC input is coupled through a capacitor and a 4.7 kΩ resistor into the transistor base summing node. The bias resistor establishes the operating point, and the collector resistor converts collector-current variations into an output voltage. The transistor stage inverts the signal. The output coupling capacitor blocks the collector DC voltage, while the supply decoupling capacitors reduce supply disturbances.

The report describes lowering the bias resistor to 220 kΩ, adding supply bypass capacitance and improving common-ground connections to reduce noise. The original simulator files are preserved, and the archived values differ from the reported hardware revision.

## LTspice simulation

![Original LTspice schematic](images/ltspice-schematic.jpeg)

![Original LTspice waveform](images/ltspice-waveforms.jpeg)

Download [audio-mixer.asc](simulation/audio-mixer.asc) and open it in LTspice. The supplied file uses three sine-wave sources and a transient-analysis command. Important: the archived file labels R4 as `2.2m` and R5 as `3.9`, which LTspice interprets as 2.2 milliohms and 3.9 ohms, not 2.2 megohms and 3.9 kilohms. Check these against the report; use `2.2Meg` (or the reported revised 220k) and `3.9k` when intentionally reproducing that design. Verify the transistor model and connect an appropriate output load/reference before interpreting waveforms. The historical screenshot is retained as supplied, not a newly verified performance measurement.

## Proteus simulation

![Original Proteus schematic](images/proteus-schematic.jpeg)

Open [audio-mixer.pdsprj](simulation/audio-mixer.pdsprj) in Proteus. This is the original project archive with its native project extension. The original simulation references three local MP3 paths; those audio files were not supplied. Reassign the inputs to your own authorized audio files or simulator test-tone sources.

## Hardware implementation

![Breadboard, two audio input devices and speaker](images/hardware-photo-1.webp)

![Complete hardware setup and regulated DC power supply](images/hardware-photo-2.webp)

Additional hardware photographs:
- [Breadboard and speaker](images/breadboard-speaker.jpeg)
- [Power supply and circuit](images/hardware-test-setup.jpeg)
- [Complete setup from report](images/hardware-complete-setup.jpeg)

[View the hardware demonstration video (MP4)](video/hardware-demonstration.mp4)

The original video sequence shows the prototype and speaker. Its audio track is omitted for the public version because the test used music playback; the video does not independently demonstrate audible mixing after muting.

## Results and limitations

The supplied report states that mixing and output stability improved following the bias, bypass and grounding changes. This is a qualitative reported result, not a new measured gain, distortion or noise-floor result. A single common-emitter signal stage is not generally a dedicated low-impedance speaker driver: a suitable high-impedance load or a separate audio amplifier may be needed. Validate the bias and effective output loading for the intended application.

## Project files

- [Technical report](docs/technical-report.pdf)
- [Implementation notes and reproduction details](docs/implementation-notes.md)
- [LTspice schematic](simulation/audio-mixer.asc)
- [Proteus project](simulation/audio-mixer.pdsprj)
- [Images and waveforms](images/)
- [Hardware video](video/hardware-demonstration.mp4)

The public technical report retains the original technical pages, excluding the academic cover. The simulator files were checked for format/archive integrity, not rerun in LTspice or Proteus.
