# DX7II Voice Parameters

## Voice Data Structure

Each DX7II voice contains the same FM synthesis parameters as the original DX7, plus additional "Voice Effect" parameters.

---

## Operator Parameters (Buttons 8–11)

Each of the 6 operators has the following parameters:

### Button 8: Operator Output Level

| Parameter | Range | Description |
|-----------|-------|-------------|
| Output Level | 0–99 | Operator output amplitude |

### Button 9: Envelope Generator (EG)

4-Rate, 4-Level Envelope:

```
Level
  ^
  |     L1----
  |    /      \
  |   /        \L2
  |  /          \
  | /            \L3-----
  +-----------------------> Time
     R1   R2   R3   
                    Key Off → R4 → L4
```

| Parameter | Range | Description |
|-----------|-------|-------------|
| Rate 1 | 0–99 | Attack rate (speed to L1) |
| Rate 2 | 0–99 | Decay 1 rate (speed to L2) |
| Rate 3 | 0–99 | Decay 2 rate (speed to L3) |
| Rate 4 | 0–99 | Release rate (speed to L4) |
| Level 1 | 0–99 | Attack peak level |
| Level 2 | 0–99 | First decay target |
| Level 3 | 0–99 | Sustain level |
| Level 4 | 0–99 | Release target (usually 0) |

### Button 10: Keyboard Scaling

#### Level Scaling

| Parameter | Range | Description |
|-----------|-------|-------------|
| Break Point | A-1 to C8 | Center point for scaling |
| Left Curve | -Lin, -Exp, +Exp, +Lin | Curve type below break point |
| Right Curve | -Lin, -Exp, +Exp, +Lin | Curve type above break point |
| Left Depth | 0–99 | Scaling amount below break point |
| Right Depth | 0–99 | Scaling amount above break point |

#### Rate Scaling

| Parameter | Range | Description |
|-----------|-------|-------------|
| Rate Scaling | 0–7 | EG rate scaling across keyboard |

### Button 11: Operator Frequency

| Parameter | Range | Description |
|-----------|-------|-------------|
| Mode | Ratio, Fixed | Frequency mode |
| Coarse | 0–31 (Ratio) or freq (Fixed) | Base frequency multiplier/value |
| Fine | 0–99 | Fine tuning |
| Detune | -7 to +7 | Pitch detune |

**Ratio Mode**: Frequency = Carrier Freq × Coarse × (1 + Fine/100)
**Fixed Mode**: Frequency = Fixed Hz value

---

## Global Voice Parameters

### Button 7: Algorithm & Feedback

| Parameter | Range | Description |
|-----------|-------|-------------|
| Algorithm | 1–32 | Operator routing configuration |
| Feedback | 0–7 | Self-modulation amount (applied to specific operator per algorithm) |

### Button 12: LFO

| Parameter | Range | Description |
|-----------|-------|-------------|
| Speed | 0–99 | LFO frequency |
| Delay | 0–99 | Time before LFO effect starts |
| AMD | 0–99 | Amplitude Modulation Depth |
| PMD | 0–99 | Pitch Modulation Depth |
| Wave | Triangle, Saw Down, Saw Up, Square, Sine, Sample & Hold | LFO waveform |
| Sync | OFF, ON | LFO sync to key-on |

#### LFO Mode (DX7II New)
| Parameter | Range | Description |
|-----------|-------|-------------|
| LFO Mode | Single, Multi | LFO behavior across voices |

- **Single**: All 16 voices share same LFO phase (like DX7)
- **Multi**: Each voice has independent LFO phase

### Button 13: Pitch Envelope Generator

```
Level
  ^
  |     L1----
  |    /      \
  |   /        \L2
  |  /          \
  | /            \L3-----L4
  +-----------------------> Time
     R1   R2   R3   R4
```

| Parameter | Range | Description |
|-----------|-------|-------------|
| Rate 1 | 0–99 | Speed to Level 1 |
| Rate 2 | 0–99 | Speed to Level 2 |
| Rate 3 | 0–99 | Speed to Level 3 |
| Rate 4 | 0–99 | Speed to Level 4 |
| Level 1 | 0–99 | Initial pitch offset |
| Level 2 | 0–99 | Second pitch target |
| Level 3 | 0–99 | Sustain pitch offset |
| Level 4 | 0–99 | Release pitch target |

#### Pitch EG Range (DX7II New)

| Parameter | Range | Description |
|-----------|-------|-------------|
| Range | 1/2, 1, 2, 8 | Maximum pitch deviation |

| Value | Max Pitch Change |
|-------|-----------------|
| 1/2 | 6 semitones |
| 1 | 1 octave |
| 2 | 2 octaves |
| 8 | 8 octaves |

#### Pitch EG Velocity (DX7II New)

| Parameter | Range | Description |
|-----------|-------|-------------|
| Velocity | 0–7 | Velocity sensitivity of Pitch EG depth |

---

## Voice Effect Parameters (Buttons 23–26)

These parameters are stored per-voice (unlike DX7 which had global Function settings).

### Button 23: Portamento & Key Mode

| Parameter | Range | Description |
|-----------|-------|-------------|
| Portamento Mode | Fingered, Full Time | When portamento applies |
| Portamento Time | 0–99 | Glide speed |

#### Key Mode (DX7II New)

| Parameter | Range | Description |
|-----------|-------|-------------|
| Key Mode | Poly, Mono, Unison Poly, Unison Mono | Voice allocation mode |

| Mode | Notes | Polyphony (Single) |
|------|-------|-------------------|
| Poly (Polyphonic) | Standard polyphonic | 16 |
| Mono (Monophonic) | One note at a time | 1 |
| Unison Poly | Multiple voices per note, polyphonic | 4 |
| Unison Mono | Multiple voices per note, one note | 1 |

### Button 24: Mod Wheel & Foot Controller

| Parameter | Range | Description |
|-----------|-------|-------------|
| MW Pitch Range | 0–99 | Mod wheel → pitch modulation |
| MW Amplitude | 0–99 | Mod wheel → amplitude modulation |
| MW EG Bias | 0–99 | Mod wheel → EG bias |
| FC1 Pitch | 0–99 | Foot Controller 1 → pitch |
| FC1 Amplitude | 0–99 | Foot Controller 1 → amplitude |
| FC1 EG Bias | 0–99 | Foot Controller 1 → EG bias |

### Button 25: Breath Controller & Aftertouch

| Parameter | Range | Description |
|-----------|-------|-------------|
| BC Pitch Range | 0–99 | Breath controller → pitch |
| BC Amplitude | 0–99 | Breath controller → amplitude |
| BC EG Bias | 0–99 | Breath controller → EG bias |
| BC Pitch Bias | 0–99 | Breath controller → pitch bias |
| AT Pitch Range | 0–99 | Aftertouch → pitch |
| AT Amplitude | 0–99 | Aftertouch → amplitude |
| AT EG Bias | 0–99 | Aftertouch → EG bias |
| AT Pitch Bias | 0–99 | Aftertouch → pitch bias |

### Button 26: Pitch Bend & Foot Controller 2

| Parameter | Range | Description |
|-----------|-------|-------------|
| PB Range | 0–12 | Pitch bend range in semitones |
| PB Step | 0–12 | Pitch bend step (0 = smooth) |

#### Pitch Bend Mode (DX7II New)

| Mode | Chord Notes Affected | Sustained Notes |
|------|---------------------|-----------------|
| Normal | All | Yes |
| Low | Lowest only | Yes |
| High | Highest only | Yes |
| Key On | All | No |

| Parameter | Range | Description |
|-----------|-------|-------------|
| FC2 Volume | 0–99 | Foot Controller 2 → volume |

---

## Operator Sensitivity Parameters

### Amplitude Modulation Sensitivity (per operator)
- **Range**: 0–3
- **Description**: How much operator responds to LFO AMD

### Key Velocity Sensitivity (per operator)
- **Range**: 0–7
- **Description**: How much operator output responds to key velocity

---

## Voice Name

- **Length**: 10 characters
- **Character Set**: Upper case, Lower case, Numbers, Symbols

---

## Fractional Scaling (DX7II New)

### Overview
- More precise level control than standard Level Scaling
- Sets output level for 3-note groups across entire keyboard
- Resolution: 0–255 (vs 0–99 for standard parameters)
- Stored separately from voice data (in cartridge)
- 64 Fractional Scaling memories match 64 Internal voices

### Data Structure
- Keyboard divided into groups of 3 notes
- Each group has independent level setting (0–255)
- Total of approximately 43 groups covering full MIDI range

---

## Edit Mode Operations

### Operator Select
- Buttons 1–6 select operators for editing
- Active in Voice Edit Mode

### Operator On/Off
- Buttons 17–22 toggle operator output
- Used for isolating operators during editing

### EG Copy
- Hold Store/EG Copy button
- Press destination operator button (1–6)
- Copies current operator's EG to destination
