# Electronic Music Production & Audio Electronics

This is planning/reference material for a possible future Music section, not a published post yet.
Written by Matt, saved 2026-12-21 by main-PC Claude. Verification notes are at the bottom.

**For lab-PC Claude:** this project runs on the hardware-lab PC (the music production workstation). Updated 2026-12-24: the Circuit Tracks and UMC202HD are here and the FM-1 is awaiting delivery, so Project 01 can start. See `equipment-inventory.md` in this folder for current gear; it is newer than the gear and purchase lists below. It reuses the bench and printer in `notes/hardware-hacking/project-context.md`.

## Project Overview

New hobby focused on electronic music production, sound design, audio electronics and building custom electronic instruments.

I have limited musical instrument experience and poor rhythm. I am interested in creating music through step sequencing, MIDI programming, sampling, sound manipulation and virtual instruments rather than traditional live instrumental performance.

The intended workflow is hardware-first hybrid production: experiment and compose using standalone physical equipment, then transfer audio and MIDI to a PC for arrangement, additional instrumentation, mixing and final production.

No specific genre commitment. Musical interests include:

- Melodic punk and metal
- Industrial metal
- Indie folk
- Lo-fi
- Dark ambient
- Dungeon synth
- Dark synthwave
- Trip-hop
- Fantasy and video game soundtracks

## Existing Music Hardware

- M-VAVE FM-1 (also listed under TZT branding)
- Six-operator FM synthesizer
- 32 FM algorithms
- Three-channel MIDI capability as advertised
- 3.5mm audio output
- 3.5mm MIDI input
- USB-C connectivity
- Advertised USB MIDI and USB Audio support

Exact USB Audio functionality and TRS MIDI wiring should be verified on the physical unit.

## Existing Supporting Hardware

Computers:
- Hardware-lab PC with RTX 5070 Ti: primary music production workstation.
- GMKtec EVO-X2, Ryzen AI Max+ 395, 64GB unified memory: experimental local AI and audio processing.
- Main gaming PC reserved primarily for gaming.

Electronics:
- 4x RP2040 Pico-compatible development boards.
- BOJACK 480-piece electronics component kit.
- Breadboard, resistors, capacitors, potentiometer and jumper wires.
- WEP 882D soldering and hot-air station.
- Helping-hands stations.
- KOTTO fume extractor.
- Digital soldering microscope.
- Digital multimeters and probes.
- Precision screwdriver and repair tools.

Fabrication:
- Bambu Lab A1 Combo with AMS Lite.
- OpenSCAD for parametric CAD.
- Bambu Studio for slicing.
- Dremel rotary tool.

Reuse existing hardware whenever practical. Do not recommend redundant purchases.

## Planned Purchases

Primary equipment:
- Novation Circuit Tracks groovebox: approximately $400.
- Behringer UMC202HD USB audio interface: approximately $90.
- 5-pin DIN to 3.5mm TRS Type A MIDI cable: approximately $12, pending verification.
- 3.5mm stereo TRS to dual 1/4-inch TS audio cable: approximately $12.
- Two 1/4-inch TS audio cables: approximately $15.
- USB-C data cable if needed: approximately $8.
- Headphone adapter if needed: approximately $5.

Estimated initial budget: $542.

Optional future purchases:
- Studio headphones.
- Studio monitors.
- Powered USB hub.
- Potentiometers and rotary encoders.
- Momentary push buttons.
- OLED displays.
- Addressable LEDs.
- External ADC chips.
- Perfboards.
- Additional synthesizers and samplers only when a specific need is identified.

## Planned Signal Flow

MIDI:
- Circuit Tracks MIDI OUT to FM-1 MIDI IN.
- Circuit Tracks acts as the central sequencer and tempo controller.

Audio:
- FM-1 stereo output to Circuit Tracks audio inputs 1 and 2.
- Circuit Tracks left/right outputs to UMC202HD line inputs.
- UMC202HD connected to hardware-lab PC via USB.

Computer connectivity:
- Circuit Tracks connected to PC via USB MIDI.
- FM-1 connected to PC via USB when needed.
- Audio interface used for recording and monitoring.

Standalone mode:
- Circuit Tracks and FM-1 operate together without a PC.
- Headphones connected to Circuit Tracks.

Production mode:
- Record hardware audio into DAW.
- Capture MIDI where supported.
- Record separate hardware tracks in multiple passes when necessary.
- Add virtual guitars, drums, orchestral instruments and synthesizers.
- Arrange, mix and export completed compositions.

## Planned Software

Music production:
- Waveform Free
- REAPER (alternative to evaluate)
- Novation Components
- Audacity

Virtual instruments:
- Vital
- Dexed
- Surge XT
- VCV Rack
- Cardinal
- Steven Slate Drums Free
- Shreddage 3 Stratus Free

Effects:
- Neural Amp Modeler
- Valhalla Supermassive

Development:
- C/C++
- Pico SDK
- TinyUSB
- Python
- OpenSCAD
- Bambu Studio

## Project Roadmap

### Project 01: Hardware Music Workstation
- Connect and configure Circuit Tracks and FM-1.
- Verify MIDI communication.
- Configure MIDI channels.
- Verify audio routing.
- Establish standalone and PC-connected workflows.

### Project 02: First Original Composition
- Learn step sequencing.
- Create basic drum patterns.
- Create basslines and melodies.
- Learn scales and chord progressions through experimentation.
- Produce a short original track.

### Project 03: FM Synthesis Lab
- Learn carriers and modulators.
- Explore operator frequency ratios.
- Explore FM algorithms.
- Learn envelopes and modulation.
- Create custom bass, lead, bell, pad and distorted sound presets.
- Document useful patches.

### Project 04: Digital Recording Studio
- Install and configure DAW.
- Configure audio interface and MIDI devices.
- Record hardware-generated audio.
- Record and edit MIDI.
- Experiment with virtual guitars and drums.
- Complete first hardware/software hybrid track.

### Project 05: Music Workstation Fabrication
- Design angled Circuit Tracks stand.
- Design FM-1 stand.
- Design modular equipment mounting system.
- Design cable management clips.
- Design audio interface mounting bracket.
- Create printable knob caps and accessories where appropriate.

Use actual device measurements before designing fitted parts.

### Project 06: RP2040 USB MIDI Controller
Staged development:
- V1: Single potentiometer sending MIDI CC.
- V2: Multiple potentiometers and buttons.
- V3: Rotary encoders.
- V4: OLED display.
- V5: Configurable MIDI channels and CC assignments.
- V6: Custom 3D-printed enclosure.

Use USB MIDI initially. Add standards-compliant physical MIDI circuitry later.

### Project 07: Personal Sample Library
- Record environmental sounds.
- Record mechanical sounds from workshop equipment.
- Record percussion from everyday objects.
- Generate original FM synthesizer samples.
- Edit and organize samples.
- Import compatible samples into Circuit Tracks.
- Create original industrial and lo-fi drum kits.

### Project 08: RP2040 MIDI Drum Pad
- Develop button-based MIDI percussion controller.
- Add velocity-sensitive pads using suitable sensors.
- Implement adjustable sensitivity.
- Add LEDs and custom enclosure.

### Project 09: RP2040 Step Sequencer
Staged development:
- V1: Four-step MIDI sequencer.
- V2: Sixteen-step sequencer.
- V3: Adjustable tempo.
- V4: Multiple tracks.
- V5: Pattern storage.
- V6: MIDI clock synchronization.
- V7: OLED interface and physical controls.
- V8: Custom enclosure.

### Project 10: DIY Audio Effects Pedals
- Passive attenuation and audio level management.
- Simple fuzz circuit.
- Clipping distortion circuit.
- Tone controls.
- Active buffer.
- Digital effects experimentation.
- Custom 3D-printed enclosures.

Account for synthesizer line levels, pedal input levels, power requirements and grounding.

### Project 11: DIY Drone Synthesizer
- Basic oscillator circuits.
- Multiple oscillators.
- Frequency controls.
- Modulation.
- Filtering.
- Distortion and texture generation.
- Audio output conditioning.
- Custom enclosure.

### Project 12: DIY Digital Synthesizer
- RP2040 waveform generation.
- Basic sine, square, triangle and sawtooth waves.
- Envelope generation.
- MIDI note input.
- Polyphony experimentation.
- External DAC or suitable audio output circuit.
- FM synthesis experimentation.
- Physical controls and enclosure.

### Project 13: Modular Synthesizer Experiments
- Begin with VCV Rack.
- Learn signal flow and control voltage.
- Experiment with oscillators, filters, envelopes and LFOs.
- Design standalone low-voltage experimental modules.
- Evaluate Eurorack compatibility later.

### Project 14: Custom Groovebox
Long-term engineering project.

Potential features:
- Multi-track sequencing.
- Sample playback.
- Drum synthesis.
- MIDI input/output.
- USB connectivity.
- Physical pads and rotary encoders.
- Display.
- Pattern storage.
- Audio effects.
- Custom enclosure.

Evaluate a more capable processor or single-board computer if RP2040 limitations prevent the desired functionality.

### Project 15: Lantern Original Soundtrack
Integrate music production into the existing Godot 4 action-RPG project.

Potential compositions:
- Main menu theme.
- Dungeon exploration ambience.
- Combat music.
- Boss themes.
- Safe-area music.
- Environmental sound effects.
- Item and interface sound effects.
- Seamless looping background tracks.

## Development Principles

- One project at a time.
- Break projects into small, independently testable stages.
- Do not assume musical theory knowledge.
- Prioritize step sequencing and programmed composition.
- Reuse existing electronics and fabrication equipment.
- Prefer inexpensive, modular and expandable designs.
- Verify electrical compatibility before connecting hardware.
- Use low-voltage circuits for initial audio electronics projects.
- Avoid unnecessary equipment purchases.
- Keep the main gaming PC separate from production work.
- Document projects in a lab notebook format.
- Balance engineering projects with actually creating music.
- Do not turn the hobby into an endless prerequisite of building equipment before making music.

## Claude's verification notes (2026-12-21, from web sources)

- Circuit Tracks MIDI is full-size 5-pin DIN (In, Out, Thru), not 3.5mm. So the DIN-to-3.5mm TRS cable is the right kind.
- FM-1 MIDI IN appears to be TRS Type A (a third-party manual summary says so). Not confirmed in the official manual, so still check the unit/manual before buying.
- Circuit Tracks has two mono 1/4" audio inputs (can be set as one stereo pair). Max input level is -2 dBu, so keep the FM-1 volume moderate to avoid clipping. The 3.5mm-to-dual-1/4" TS cable fits.
- Circuit Tracks does NOT send audio over USB (USB is MIDI only). Recording through the UMC202HD, as planned, is the right approach.
- Circuit Tracks also has a 3.5mm analog Sync Out (5V clock), useful later for the RP2040 sequencer or modular experiments.
