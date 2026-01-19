# MOZART Architecture

> Technical overview of MOZART's architecture, based on LMMS with significant modifications.

## Overview

MOZART is a fork of LMMS focused on:
- Streamlined codebase (80-100K LOC vs LMMS's 160K)
- FL Studio-style workflow
- Enhanced audio recording
- Modern VST integration

## Core Classes

### Engine (LmmsCore)

The central hub holding references to all major subsystems:

```
Engine
├── Song          # Project/playback control
├── AudioEngine   # Audio rendering
├── Mixer         # Channel mixing
└── PatternStore  # Pattern management
```

### Song

Controls playback and serves as the top-level project container:
- Manages tracks (InstrumentTrack, SampleTrack)
- Handles BPM and time signature
- Controls play/pause/stop/record

### AudioEngine

Renders audio independent of backends:
- Manages audio device connections (ASIO, CoreAudio, JACK)
- Processes MIDI input
- Handles plugin audio
- **MOZART Addition**: Audio recording buffers

### Track Types

| Track Type | Purpose | MOZART Status |
|------------|---------|---------------|
| InstrumentTrack | MIDI instruments/VSTs | ✅ Keep |
| SampleTrack | Audio clips/recording | ✅ Enhanced |
| AutomationTrack | Parameter automation | ⚡ Simplified |
| BBTrack | Pattern containers | ✅ Keep |

### Plugin System

```
Plugin (base)
├── Instrument    # Sound generators (VST instruments)
└── Effect        # Signal processors (VST effects)
```

## Removed Components

### Instruments Removed
- ZynAddSubFX (complex additive synth)
- LB302 (bass synth)
- Mallets (STK percussions)
- Sid (C64 emulation)
- SF2Player (SoundFont)

### Effects Removed
- All LADSPA effects (use VST instead)

### Why?
1. Reduce binary size
2. Simplify maintenance
3. Focus on VST ecosystem
4. Faster build times

## New MOZART Components

### AudioRecorder

New class for managing audio recording:

```cpp
class AudioRecorder {
    // Multi-track recording buffers
    // Punch-in/punch-out logic
    // Take management for comping
};
```

### MidiLearn

Controller mapping system:

```cpp
class MidiLearn {
    // CC -> Parameter mapping
    // Controller presets
};
```

### ExportEngine

Enhanced export system:

```cpp
class ExportEngine {
    // Stem export
    // Render queue
    // Metadata tagging
};
```

## Directory Structure

```
mozart/
├── src/
│   ├── core/           # Engine, Song, AudioEngine
│   ├── gui/            # Qt UI components
│   │   ├── editors/    # Piano Roll, Pattern Editor
│   │   ├── widgets/    # Custom controls
│   │   └── themes/     # Visual themes
│   ├── tracks/         # Track implementations
│   ├── plugins/        # Plugin hosting
│   └── midi/           # MIDI handling
├── plugins/            # Built-in plugins (minimal)
├── data/               # Resources, themes
├── tests/              # Unit tests
└── docs/               # Documentation
```

## Audio Signal Flow

```
MIDI Input → InstrumentTrack → VST Plugin → Track Output
                                               ↓
USB Mic → AudioRecorder → SampleTrack ───────→ Mixer Channels
                                               ↓
                                          Send FX Buses
                                               ↓
                                          Master Chain
                                               ↓
                                          Audio Output
```

## Build Configuration

Key CMake options:

| Option | Default | Description |
|--------|---------|-------------|
| WANT_VST | ON | VST2/VST3 support |
| WANT_JACK | ON | JACK audio backend |
| WANT_PORTAUDIO | ON | PortAudio backend |
| WANT_ALSA | ON | ALSA support (Linux) |
| WANT_PULSEAUDIO | ON | PulseAudio (Linux) |
| WANT_LADSPA | OFF | Disabled in MOZART |

## Testing

```bash
# Build with tests
cmake -DBUILD_TESTING=ON ..

# Run all tests
ctest --output-on-failure

# Run specific test
./tests/test_audio_engine
```
