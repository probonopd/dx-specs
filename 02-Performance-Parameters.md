# DX7II Performance Data Format

## Performance Memory Structure

Each Performance Memory contains settings for combining and controlling up to two voices (A and B).

### Performance Parameters Overview

| Button | Parameter Group | Parameters |
|--------|----------------|------------|
| 27 | Controllers | FS1, FS2, CS1, CS2 assignments |
| 28 | Voice Mode & Volume | Voice Mode, Total Volume, Balance, Detune, Split Point |
| 29 | Note/Tuning | Note Shift A, Note Shift B, EG Forced Damp, Micro Tuning |
| 30 | Pan | Pan Mode, Pan Select, Pan Range, Pan EG |

---

## Detailed Parameter Specifications

### Button 28 Parameters (Voice Mode & Volume)

#### Voice Mode
- **Range**: Single, Dual, Split
- **Description**: Determines how voices A and B are used

| Mode | Voice A | Voice B | Description |
|------|---------|---------|-------------|
| Single | Active | - | One voice, full keyboard |
| Dual | Active | Active | Both voices layered |
| Split | Left side | Right side | Keyboard split |

#### Total Volume
- **Range**: 0–99
- **Description**: Master volume for the entire Performance

#### Balance
- **Range**: -50 to +50
- **Description**: Relative volume between Voice A and Voice B
  - -50 = Voice A only
  - 0 = Equal
  - +50 = Voice B only

#### Dual Detune
- **Range**: 0–7
- **Description**: Pitch offset between Voice A and Voice B in Dual/Split modes

| Value | Effect |
|-------|--------|
| 0 | No detune |
| 1 | Slight detune |
| ... | Progressive detune |
| 7 | Maximum detune |

- Voice A is shifted UP
- Voice B is shifted DOWN
- Equal amounts in opposite directions

#### Split Point
- **Range**: C-2 to G8 (by half steps)
- **Description**: Keyboard split point for Split Mode
- **Note**: In Voice Split Mode (not Performance), split point is fixed at C3

---

### Button 29 Parameters (Note/Tuning)

#### Note Shift A / Note Shift B
- **Range**: -24 to +24 semitones (±2 octaves)
- **Description**: Transposition for each voice
- **Note**: Added to/subtracted from the Voice's own Note Shift setting

#### EG Forced Damp
- **Range**: OFF, ON
- **Description**: Controls envelope behavior when voice stealing occurs

| Setting | Behavior |
|---------|----------|
| OFF | New notes continue existing envelope (no retrigger) |
| ON | Envelope retriggers from beginning for each new note |

**Use case**: When playing more notes than polyphony allows (especially in Dual mode where 16 voices → 8 note polyphony)

#### Micro Tuning Enable (A/B)
- **Range**: OFF, ON (per voice)
- **Description**: Enables micro tuning for each voice independently

#### Micro Tuning Select
- **Range**: 1–11 (presets), User 1, User 2, Cartridge 1–63
- **Presets**:

| # | Tuning Name | Key-dependent |
|---|-------------|---------------|
| 1 | Equal Temperament | No |
| 2 | Pure (Major) | Yes |
| 3 | Pure (Minor) | Yes |
| 4 | Mean Tone | Yes |
| 5 | Pythagorean | Yes |
| 6 | Werckmeister | No |
| 7 | Kirnberger | No |
| 8 | Vallotti & Young | No |
| 9 | 1/4 Shifted Equal | No |
| 10 | 1/4 Tone | No |
| 11 | 1/8 Tone | No |

---

### Button 30 Parameters (Pan)

#### Pan Enable
- **Global**: ON/OFF via front panel button
- **Requires**: Both audio outputs connected

#### Pan Mode
- **Range**: 0–3

| Mode | Voice A | Voice B | Type | Description |
|------|---------|---------|------|-------------|
| 0 | Combined | Combined | Pan | Stereo positioning of combined output |
| 1 | Active | Active | Level | Both voice levels modulated |
| 2 | Active | OFF | Level | Only Voice A level modulated |
| 3 | OFF | Active | Level | Only Voice B level modulated |

#### Pan Select (Source)
- **Range**: LFO, Velocity, Key Number

| Source | Behavior (Pan Mode 0) | Behavior (Modes 1-3) |
|--------|----------------------|---------------------|
| LFO | Stereo position oscillates | Output level oscillates |
| Velocity | Soft→A, Hard→B | Velocity controls level |
| Key Number | Low→A, High→B (centered at C3) | Key position controls level |

**Note**: Pan/Level effects are GLOBAL (affect all currently sounding notes)

#### Pan Range
- **Range**: 0–99
- **Description**: Intensity/depth of pan effect

#### Pan EG (Envelope Generator)

4-rate, 4-level envelope for automated pan movement:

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
| Rate 1 | 0–99 | Speed to reach Level 1 |
| Rate 2 | 0–99 | Speed to reach Level 2 |
| Rate 3 | 0–99 | Speed to reach Level 3 |
| Rate 4 | 0–99 | Speed to reach Level 4 |
| Level 1 | 0–99 | First target level |
| Level 2 | 0–99 | Second target level |
| Level 3 | 0–99 | Third target level (sustain) |
| Level 4 | 0–99 | Release target level |

---

### Button 27 Parameters (Controllers)

#### Footswitch 1 (Sustain)
- **Function**: Sustain pedal
- **Voice Assignment**: A, B, or Both
- **Range** (per voice): OFF, A, B, Both

#### Footswitch 2
- **Function Modes**: Sustain, Portamento, Key Hold (Sostenuto), Soft
- **Voice Assignment**: A, B, or Both

| Mode | Behavior |
|------|----------|
| Sustain | Standard sustain pedal |
| Portamento | Portamento active only while pressed |
| Key Hold | Sostenuto - sustains only notes held when pressed |
| Soft | Softens timbre and volume (amount set by Range) |

#### Footswitch 2 Range
- **Range**: 0–99
- **Applies to**: Soft pedal mode

#### Continuous Slider 1 & 2
- **Voice Assignment**: A, B, or Both
- **Assignable Parameters**: See Controller Assignment Table

---

## Controller Assignment Table (CS1/CS2)

Total of 105 assignable FM parameters per slider:

| Category | Parameters |
|----------|------------|
| Operator 1-6 | Total Level, AMP Mod Sens, Key Velocity, EG Levels 1-4, EG Rates 1-4, OSC Detune, Frequency Fine, Frequency Coarse |
| Global | Algorithm, Feedback Level |
| LFO | Speed, Delay, Wave, AMD, PMD, PMS |
| Pitch EG | Rates 1-4, Levels 1-4 |
| Performance | Portamento Time, Dual Detune, Pan Select, Output Balance, Total Volume |
| None | No Effect |

---

## Performance Name

- **Length**: 20 characters maximum
- **Character Set**: Upper case (via Cartridge button), Lower case (via Internal button)

---

## Polyphony in Different Modes

| Key Mode | Single | Dual | Split |
|----------|--------|------|-------|
| Polyphonic | 16 | 8 | 8 + 8 |
| Monophonic | 1 | 1 | 1 + 1 |
| Unison Poly | 4 | 2 | 2 + 2 |
| Unison Mono | 1 | 1 | 1 + 1 |

**Note**: In Split mode, actual polyphony depends on individual voice key mode settings.
