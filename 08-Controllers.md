# DX7II Controllers Specification

## Controller Overview

The DX7II features extensive controller routing capabilities. Controller settings can be stored per-voice (Voice Effect data) or per-performance.

---

## Physical Controllers

### Pitch Bend Wheel
- **Location**: Far left of keyboard
- **Range**: ±12 semitones (configurable)
- **Resolution**: 7-bit MIDI

#### Pitch Bend Modes (DX7II New)

| Mode | Affected Notes | Sustained Notes |
|------|---------------|-----------------|
| Normal | All currently playing | Yes |
| Low | Lowest note only | Yes |
| High | Highest note only | Yes |
| Key On | All currently playing | No |

#### Parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| PB Range | 0–12 | Semitones of bend |
| PB Step | 0–12 | Quantization (0=smooth) |
| PB Mode | 0–3 | Normal/Low/High/Key On |

---

### Modulation Wheel
- **Location**: Near left of keyboard (right of pitch bend)
- **MIDI CC**: 1

#### Destinations

| Parameter | Range | Description |
|-----------|-------|-------------|
| MW → Pitch | 0–99 | Vibrato depth |
| MW → Amplitude | 0–99 | Tremolo depth |
| MW → EG Bias | 0–99 | Envelope level offset |

---

### Aftertouch (Channel Pressure)
- **Type**: Channel (monophonic), not polyphonic
- **MIDI**: Channel Pressure message

#### Destinations

| Parameter | Range | Description |
|-----------|-------|-------------|
| AT → Pitch | 0–99 | Pitch modulation depth |
| AT → Amplitude | 0–99 | Amplitude modulation depth |
| AT → EG Bias | 0–99 | Envelope level offset |
| AT → Pitch Bias | 0–99 | Direct pitch offset |

---

### Breath Controller
- **Connection**: Mini-jack, front panel
- **MIDI CC**: 2

#### Destinations

| Parameter | Range | Description |
|-----------|-------|-------------|
| BC → Pitch | 0–99 | Pitch modulation depth |
| BC → Amplitude | 0–99 | Amplitude modulation depth |
| BC → EG Bias | 0–99 | Envelope level offset |
| BC → Pitch Bias | 0–99 | Direct pitch offset |

---

### Foot Controller 1 (FC1)
- **Connection**: Back panel, 1/4" TRS
- **MIDI CC**: 4

#### Destinations

| Parameter | Range | Description |
|-----------|-------|-------------|
| FC1 → Pitch | 0–99 | Pitch modulation depth |
| FC1 → Amplitude | 0–99 | Amplitude modulation depth |
| FC1 → EG Bias | 0–99 | Envelope level offset |

#### Special Mode
FC1 can mirror CS1 parameter assignment (Performance Mode only)

---

### Foot Controller 2 (FC2)
- **Connection**: Back panel, 1/4" TRS
- **MIDI CC**: 7 (default, volume)

#### Destination

| Parameter | Range | Description |
|-----------|-------|-------------|
| FC2 → Volume | 0–99 | Volume control depth |

---

### Footswitch 1 (FS1)
- **Connection**: Back panel
- **Function**: Sustain pedal
- **MIDI CC**: 64

#### Parameters

| Parameter | Options | Description |
|-----------|---------|-------------|
| Voice Select | A, B, Both | Which voice(s) affected |

---

### Footswitch 2 (FS2)
- **Connection**: Back panel
- **Multi-function**: Configurable

#### Modes

| Mode | MIDI CC | Behavior |
|------|---------|----------|
| Sustain | 64 | Sustain pedal (same as FS1) |
| Portamento | 65 | Portamento on while pressed |
| Key Hold | 66 | Sostenuto - sustains held notes only |
| Soft | 67 | Softens timbre/volume |

#### Parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| FS2 Mode | 0–3 | Function selection |
| FS2 Voice Select | A, B, Both | Which voice(s) affected |
| FS2 Range | 0–99 | Soft pedal depth |

---

### Continuous Sliders (CS1, CS2)
- **Location**: Front panel, right of volume slider
- **Type**: Linear faders

#### Parameters

| Parameter | Options | Description |
|-----------|---------|-------------|
| CS1/CS2 Voice Select | A, B, Both | Which voice(s) affected |
| CS1/CS2 Parameter | 0–104 | Target FM parameter |

---

## Continuous Slider Assignable Parameters

### Complete Assignment Table

| # | Parameter | Description |
|---|-----------|-------------|
| 0 | No Effect | Disabled |
| 1 | Total Volume | Performance master volume |
| 2 | Output Balance (A/B) | Dual/Split voice balance |
| 3 | Pan Select | Pan mode selection |
| 4 | Dual Detune | Detune amount |
| 5 | Algorithm | Algorithm selection |
| 6 | Feedback Level | Self-modulation amount |
| 7 | LFO Wave | Waveform selection |
| 8 | LFO Speed | LFO frequency |
| 9 | LFO Delay | LFO fade-in time |
| 10 | LFO PMS | Pitch Mod Sensitivity |
| 11 | LFO PMD | Pitch Mod Depth |
| 12 | LFO AMD | Amplitude Mod Depth |
| 13 | Pitch EG Rate 1 | Pitch envelope rate |
| 14 | Pitch EG Rate 2 | Pitch envelope rate |
| 15 | Pitch EG Rate 3 | Pitch envelope rate |
| 16 | Pitch EG Rate 4 | Pitch envelope rate |
| 17 | Pitch EG Level 1 | Pitch envelope level |
| 18 | Pitch EG Level 2 | Pitch envelope level |
| 19 | Pitch EG Level 3 | Pitch envelope level |
| 20 | Pitch EG Level 4 | Pitch envelope level |
| 21 | Portamento Time | Glide speed |

#### Per-Operator Parameters (OP 1-6)

Each operator has these parameters available:

| Base # | Parameter |
|--------|-----------|
| +0 | EG Rate 1 |
| +1 | EG Rate 2 |
| +2 | EG Rate 3 |
| +3 | EG Rate 4 |
| +4 | EG Level 1 |
| +5 | EG Level 2 |
| +6 | EG Level 3 |
| +7 | EG Level 4 |
| +8 | Key Velocity |
| +9 | AMP Mod Sensitivity |
| +10 | Total Level |
| +11 | Frequency Coarse |
| +12 | Frequency Fine |
| +13 | OSC Detune |

**Operator Base Offsets:**
| Operator | Start # |
|----------|---------|
| OP 6 | 22 |
| OP 5 | 36 |
| OP 4 | 50 |
| OP 3 | 64 |
| OP 2 | 78 |
| OP 1 | 92 |

**Example:** OP3 Total Level = 64 + 10 = 74

---

## Controller Routing Matrix

### Voice Effect Data (Stored per Voice)

| Controller | Destinations |
|------------|--------------|
| Mod Wheel | Pitch, Amplitude, EG Bias |
| Aftertouch | Pitch, Amplitude, EG Bias, Pitch Bias |
| Breath Controller | Pitch, Amplitude, EG Bias, Pitch Bias |
| Foot Controller 1 | Pitch, Amplitude, EG Bias |
| Foot Controller 2 | Volume |
| Pitch Bend | Range, Step, Mode |

### Performance Data (Stored per Performance)

| Controller | Configuration |
|------------|---------------|
| FS1 | Voice select (A/B/Both) |
| FS2 | Mode, Voice select, Range |
| CS1 | Voice select, Parameter |
| CS2 | Voice select, Parameter |

---

## Controller Value Processing

### Modulation Wheel Processing

```python
def apply_mod_wheel(
    value: int,           # 0-127 MIDI value
    pitch_sens: int,      # 0-99
    amp_sens: int,        # 0-99
    eg_bias_sens: int     # 0-99
) -> dict:
    """Calculate modulation wheel effects."""
    
    normalized = value / 127
    
    return {
        'pitch_mod': normalized * (pitch_sens / 99),
        'amp_mod': normalized * (amp_sens / 99),
        'eg_bias': normalized * (eg_bias_sens / 99)
    }
```

### Aftertouch Processing

```python
def apply_aftertouch(
    pressure: int,        # 0-127 MIDI value
    pitch_sens: int,      # 0-99
    amp_sens: int,        # 0-99
    eg_bias_sens: int,    # 0-99
    pitch_bias_sens: int  # 0-99
) -> dict:
    """Calculate aftertouch effects."""
    
    normalized = pressure / 127
    
    return {
        'pitch_mod': normalized * (pitch_sens / 99),
        'amp_mod': normalized * (amp_sens / 99),
        'eg_bias': normalized * (eg_bias_sens / 99),
        'pitch_bias': normalized * (pitch_bias_sens / 99) * 12  # semitones
    }
```

### Breath Controller Special Behavior

When Breath Controller amplitude sensitivity is set high (>50), voices may be silent without breath input. The breath controller acts as a "gate" controlling whether sound is produced.

```python
def apply_breath_controller(
    breath: int,          # 0-127 MIDI value
    amp_sens: int         # 0-99
) -> float:
    """Calculate breath-controlled amplitude."""
    
    if amp_sens > 50:
        # High sensitivity mode - breath gates the sound
        base_level = max(0, 1 - (amp_sens - 50) / 50)
        breath_contribution = (breath / 127) * ((amp_sens - 50) / 50)
        return base_level + breath_contribution
    else:
        # Normal mode - breath adds to sound
        base_level = 1.0
        breath_contribution = (breath / 127) * (amp_sens / 50)
        return base_level + breath_contribution
```

---

## MIDI Controller Mapping

### Default MIDI CC Assignments

| CC # | Controller | Notes |
|------|------------|-------|
| 1 | Modulation Wheel | Standard |
| 2 | Breath Controller | Standard |
| 4 | Foot Controller 1 | Standard |
| 5 | Portamento Time | Receive only |
| 6 | Data Entry | Transmit only |
| 7 | Volume (FC2 default) | Standard |
| 8 | Balance | Receive only |
| 10 | Pan | Receive only |
| 64 | Sustain (FS1) | Standard |
| 65 | Portamento Switch | Standard |
| 66 | Sostenuto | Standard |
| 67 | Soft Pedal | Standard |
| 96 | Data Increment | Standard |
| 97 | Data Decrement | Standard |

### Configurable CS1/CS2 MIDI CCs

- **Range**: CC 5–31
- **Receive Range**: CC 11–31
- **Note**: Values 5–8 are transmit only

---

## Volume Slider

- **Location**: Front panel, left side
- **Function**: Master output volume
- **Note**: Not MIDI controllable (hardware only)
