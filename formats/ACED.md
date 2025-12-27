# ACED - DX7II Additional Voice Data (Unpacked)

> **Source:** YamahaSynthFileFormats (DerekCook), DX7II Service Manual
> **Applies to:** DX7II, DX7IID, DX7IIFD only (NOT original DX7)
> **Size:** 73 bytes (unpacked ACED edit buffer)
> **SysEx Format ID:** 0x05

## Overview

ACED (ACcessory EDit buffer) contains DX7II-specific voice parameters that extend the base DX7 voice (VCED). These parameters include:

- Per-operator amplitude modulation enable (NEW: not in DX7)
- Per-operator scaling mode
- Extended pitch bend control
- Portamento settings
- Controller routings (Mod Wheel, Foot Controllers, Breath, Aftertouch)
- Unison detune

**IMPORTANT:** When loading voices on a DX7II, you must send BOTH VCED/VMEM AND ACED/AMEM to fully load all parameters.

---

## SysEx Message Structure

```
Byte   Value     Description
----   -----     -----------
0      F0        SysEx Start
1      43        Yamaha Manufacturer ID
2      0n        Sub-status (0=bulk dump) + Device Number (n=0-15)
3      05        Format ID: ACED
4      00        Byte Count MSB (73 = 0x0049)
5      49        Byte Count LSB
6-78   [data]    73 bytes of ACED data
79     [cs]      Checksum
80     F7        SysEx End
```

**Total SysEx Message Size:** 81 bytes

---

## ACED Data Structure (73 bytes)

### Per-Operator Parameters (0-11)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 0 | OP6 Scaling Mode | 0-1 | 0=Normal, 1=Fractional |
| 1 | OP5 Scaling Mode | 0-1 | |
| 2 | OP4 Scaling Mode | 0-1 | |
| 3 | OP3 Scaling Mode | 0-1 | |
| 4 | OP2 Scaling Mode | 0-1 | |
| 5 | OP1 Scaling Mode | 0-1 | |
| 6 | OP6 Amplitude Mod Enable | 0-7 | Extended AMS (DX7II) |
| 7 | OP5 Amplitude Mod Enable | 0-7 | |
| 8 | OP4 Amplitude Mod Enable | 0-7 | |
| 9 | OP3 Amplitude Mod Enable | 0-7 | |
| 10 | OP2 Amplitude Mod Enable | 0-7 | |
| 11 | OP1 Amplitude Mod Enable | 0-7 | |

### Pitch EG & LFO Extensions (12-15)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 12 | Pitch EG Range | 0-3 | See table below |
| 13 | LFO Key Trigger | 0-1 | 0=Single, 1=Multi (per-voice) |
| 14 | Pitch EG Velocity Sensitivity | 0-7 | Velocity → Pitch EG depth |
| 15 | Random Pitch Fluctuation | 0-7 | Random detune amount |

### Voice Mode (16)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 16 | Voice Mode | 0-3 | See table below |

### Pitch Bend (17-19)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 17 | Pitch Bend Range | 0-12 | Semitones |
| 18 | Pitch Bend Step | 0-12 | 0=smooth, 1-12=stepped |
| 19 | Pitch Bend Mode | 0-3 | See table below |

### Portamento (20-22)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 20 | Portamento Mode | 0-1 | 0=Fingered, 1=Full-time |
| 21 | Portamento Step | 0-12 | 0=smooth, 1-12=glissando steps |
| 22 | Portamento Time | 0-99 | Glide time |

### Mod Wheel Routing (23-25)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 23 | Mod Wheel → Pitch | 0-99 | Vibrato depth from MW |
| 24 | Mod Wheel → Amplitude | 0-99 | Tremolo depth from MW |
| 25 | Mod Wheel → EG Bias | 0-99 | EG rate modulation from MW |

### Foot Controller 1 Routing (26-29)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 26 | FC1 → Pitch | 0-99 | |
| 27 | FC1 → Amplitude | 0-99 | |
| 28 | FC1 → EG Bias | 0-99 | |
| 29 | FC1 → Volume | 0-99 | Expression pedal function |

### Breath Controller Routing (30-33)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 30 | Breath → Pitch | 0-99 | |
| 31 | Breath → Amplitude | 0-99 | |
| 32 | Breath → EG Bias | 0-99 | |
| 33 | Breath → Pitch Bias | 0-99 | Pitch offset (not modulation) |

### Aftertouch Routing (34-37)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 34 | Aftertouch → Pitch | 0-99 | |
| 35 | Aftertouch → Amplitude | 0-99 | |
| 36 | Aftertouch → EG Bias | 0-99 | |
| 37 | Aftertouch → Pitch Bias | 0-99 | |

### Pitch EG Rate Scaling (38)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 38 | Pitch EG Rate Scaling Depth | 0-7 | Higher notes → faster PEG |

### Reserved (39-63)

| Offset | Parameter | Description |
|--------|-----------|-------------|
| 39-63 | Reserved | 25 bytes, set to 0 |

### Foot Controller 2 Routing (64-67)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 64 | FC2 → Pitch | 0-99 | |
| 65 | FC2 → Amplitude | 0-99 | |
| 66 | FC2 → EG Bias | 0-99 | |
| 67 | FC2 → Volume | 0-99 | |

### MIDI Controller Routing (68-71)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 68 | MIDI Ctrl → Pitch | 0-99 | Assignable MIDI CC |
| 69 | MIDI Ctrl → Amplitude | 0-99 | |
| 70 | MIDI Ctrl → EG Bias | 0-99 | |
| 71 | MIDI Ctrl → Volume | 0-99 | |

### Unison & Foot Control (72)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 72 | Unison Detune | 0-7 | Detune spread in unison mode |

---

## Parameter Value Tables

### Pitch EG Range (Offset 12)

| Value | Range | Notes |
|-------|-------|-------|
| 0 | ±6 semitones (1/2 octave) | Most subtle |
| 1 | ±1 octave | Standard DX7 behavior |
| 2 | ±2 octaves | |
| 3 | ±8 octaves | Extreme sweeps |

### Voice Mode (Offset 16)

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Poly | Standard polyphonic |
| 1 | Mono | Monophonic, single voice |
| 2 | Unison Poly | Multiple voices per note, polyphonic |
| 3 | Unison Mono | Multiple voices per note, monophonic |

In Unison modes, multiple oscillator stacks are used per note with the Unison Detune spread.

### Pitch Bend Mode (Offset 19)

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Normal | Bend up and down |
| 1 | Low | Bend down only |
| 2 | High | Bend up only |
| 3 | Key On | Bend resets on each note |

### LFO Key Trigger (Offset 13)

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Single | All voices share one LFO (DX7 behavior) |
| 1 | Multi | Each voice has independent LFO phase |

---

## DX7II vs DX7 Comparison

Features present in ACED that are **NOT available on original DX7**:

| Feature | DX7 | DX7II |
|---------|-----|-------|
| Per-operator AM enable | Fixed 0-3 | 0-7 per operator |
| Pitch EG Range | Fixed ±1 oct | Selectable |
| Pitch EG Velocity | No | Yes |
| Random Pitch | No | Yes |
| Unison Mode | No | Yes |
| Multi LFO | No | Yes |
| Pitch Bend Mode | Normal only | 4 modes |
| FC2 routing | No | Yes |
| MIDI CC routing | No | Yes |
| Fractional Scaling | No | Yes |

---

## C Structure Definition

```c
typedef struct {
    // Per-operator (0-11)
    uint8_t op_scaling_mode[6];  // 0-5: OP6..OP1, 0-1
    uint8_t op_am_enable[6];     // 6-11: OP6..OP1, 0-7
    
    // Pitch EG & LFO (12-15)
    uint8_t pitch_eg_range;      // 12: 0-3
    uint8_t lfo_key_trigger;     // 13: 0-1
    uint8_t pitch_eg_velocity;   // 14: 0-7
    uint8_t random_pitch;        // 15: 0-7
    
    // Voice mode (16)
    uint8_t voice_mode;          // 16: 0-3
    
    // Pitch bend (17-19)
    uint8_t pb_range;            // 17: 0-12
    uint8_t pb_step;             // 18: 0-12
    uint8_t pb_mode;             // 19: 0-3
    
    // Portamento (20-22)
    uint8_t porta_mode;          // 20: 0-1
    uint8_t porta_step;          // 21: 0-12
    uint8_t porta_time;          // 22: 0-99
    
    // Mod Wheel (23-25)
    uint8_t mw_pitch;            // 23: 0-99
    uint8_t mw_amp;              // 24: 0-99
    uint8_t mw_eg_bias;          // 25: 0-99
    
    // Foot Controller 1 (26-29)
    uint8_t fc1_pitch;           // 26: 0-99
    uint8_t fc1_amp;             // 27: 0-99
    uint8_t fc1_eg_bias;         // 28: 0-99
    uint8_t fc1_volume;          // 29: 0-99
    
    // Breath Controller (30-33)
    uint8_t bc_pitch;            // 30: 0-99
    uint8_t bc_amp;              // 31: 0-99
    uint8_t bc_eg_bias;          // 32: 0-99
    uint8_t bc_pitch_bias;       // 33: 0-99
    
    // Aftertouch (34-37)
    uint8_t at_pitch;            // 34: 0-99
    uint8_t at_amp;              // 35: 0-99
    uint8_t at_eg_bias;          // 36: 0-99
    uint8_t at_pitch_bias;       // 37: 0-99
    
    // Pitch EG Rate Scaling (38)
    uint8_t peg_rate_scaling;    // 38: 0-7
    
    // Reserved (39-63)
    uint8_t reserved[25];        // Set to 0
    
    // Foot Controller 2 (64-67)
    uint8_t fc2_pitch;           // 64: 0-99
    uint8_t fc2_amp;             // 65: 0-99
    uint8_t fc2_eg_bias;         // 66: 0-99
    uint8_t fc2_volume;          // 67: 0-99
    
    // MIDI Controller (68-71)
    uint8_t midi_ctrl_pitch;     // 68: 0-99
    uint8_t midi_ctrl_amp;       // 69: 0-99
    uint8_t midi_ctrl_eg_bias;   // 70: 0-99
    uint8_t midi_ctrl_volume;    // 71: 0-99
    
    // Unison (72)
    uint8_t unison_detune;       // 72: 0-7
    
} ACED_Voice;  // 73 bytes
```

---

## Default Values (for DX7 voices)

When loading a DX7 voice (which has no ACED data), use these defaults:

```c
ACED_Voice default_aced = {
    .op_scaling_mode = {0, 0, 0, 0, 0, 0},
    .op_am_enable = {0, 0, 0, 0, 0, 0},
    .pitch_eg_range = 1,      // ±1 octave (DX7 standard)
    .lfo_key_trigger = 0,     // Single LFO
    .pitch_eg_velocity = 0,
    .random_pitch = 0,
    .voice_mode = 0,          // Poly
    .pb_range = 2,            // 2 semitones
    .pb_step = 0,             // Smooth
    .pb_mode = 0,             // Normal
    .porta_mode = 0,          // Fingered
    .porta_step = 0,          // Smooth
    .porta_time = 0,
    .mw_pitch = 50,           // Some default vibrato
    .mw_amp = 0,
    .mw_eg_bias = 0,
    .fc1_pitch = 0,
    .fc1_amp = 0,
    .fc1_eg_bias = 0,
    .fc1_volume = 0,
    .bc_pitch = 50,
    .bc_amp = 50,
    .bc_eg_bias = 0,
    .bc_pitch_bias = 0,
    .at_pitch = 0,
    .at_amp = 0,
    .at_eg_bias = 0,
    .at_pitch_bias = 0,
    .peg_rate_scaling = 0,
    .reserved = {0},
    .fc2_pitch = 0,
    .fc2_amp = 0,
    .fc2_eg_bias = 0,
    .fc2_volume = 0,
    .midi_ctrl_pitch = 0,
    .midi_ctrl_amp = 0,
    .midi_ctrl_eg_bias = 0,
    .midi_ctrl_volume = 0,
    .unison_detune = 0
};
```

---

## Related Formats

- [VCED.md](VCED.md) - Base DX7 voice format (required with ACED)
- [AMEM.md](AMEM.md) - Packed 32-voice ACED bulk format
- [VMEM.md](VMEM.md) - Packed 32-voice base format
- [SysEx-Common.md](SysEx-Common.md) - Checksum calculation
