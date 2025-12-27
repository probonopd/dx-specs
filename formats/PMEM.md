# PMEM - DX7II Performance Memory

> **Source:** YamahaSynthFileFormats (DerekCook), DX7II Service Manual
> **Applies to:** DX7II, DX7IID, DX7IIFD only (NOT original DX7)
> **Size per Performance:** 51 bytes
> **Total Bulk Size:** 1642 bytes (10 bytes header + 32 × 51 bytes)
> **SysEx Format ID:** 0x7E (Universal)

## Overview

PMEM (Performance MEMory) stores DX7II Performance data. A Performance allows:

- Dual voice layering (two voices played simultaneously)
- Split keyboard (different voices above/below split point)
- Voice balance and detuning
- Per-voice note shift
- Pan/stereo control with envelope
- Microtuning selection
- Footswitch and slider assignments

The DX7II stores 32 performances internally.

---

## SysEx Message Structure (32-Performance Bulk)

```
Byte      Value     Description
----      -----     -----------
0         F0        SysEx Start
1         43        Yamaha Manufacturer ID
2         0n        Sub-status (0=bulk dump) + Device Number (n=0-15)
3         7E        Format ID: Universal/PMEM
4         0C        Byte Count MSB (1642 = 0x066A)
5         6A        Byte Count LSB
6-15      [name]    10-byte classification name
16-1657   [data]    1632 bytes (32 × 51 bytes)
1658      [cs]      Checksum
1659      F7        SysEx End
```

**Total SysEx Message Size:** 1660 bytes

---

## Classification Name (10 bytes)

The first 10 bytes after the byte count contain a classification name for the bank, typically spaces or a label like "PERFORM  ".

---

## Performance Data Structure (51 bytes each)

### Bytes 0-16: Core Parameters

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 0 | Voice Mode | 0-2 | See table below |
| 1 | Voice Number A | 0-63 | Internal voice number |
| 2 | Voice Number B | 0-63 | For Dual/Split modes |
| 3 | Microtuning Table Select | 0-74 | See table below |
| 4 | Microtuning Key | 0-11 | Root key (0=C, 11=B) |
| 5 | Microtuning Switch | 0-3 | Voice A/B enable |
| 6 | Dual Detune | 0-7 | Voice B detune amount |
| 7 | Split Point | 0-127 | MIDI note number |
| 8 | EG Forced Damping | 0-1 | Force EG release on note-off |
| 9 | Sustain Footswitch | 0-2 | Assign to A, B, or Both |
| 10 | Footswitch Assign | 0-2 | A, B, or Both |
| 11 | Footswitch Mode | 0-3 | Sustain, Porta, Hold, Soft |
| 12 | Soft Pedal Range | 0-99 | Effect amount |
| 13 | Note Shift A | 0-48 | 24=no shift, ±24 semitones |
| 14 | Note Shift B | 0-48 | 24=no shift, ±24 semitones |
| 15 | Volume Balance | 0-99 | Voice A/B balance |
| 16 | Total Volume | 0-99 | Master output level |

### Bytes 17-20: Continuous Slider Assignments

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 17 | Continuous Slider 1 Target | 0-2 | Voice assign (A/B/Both) |
| 18 | Continuous Slider 2 Target | 0-2 | Voice assign (A/B/Both) |
| 19 | CS1/CS2 Parameter Assign | 0-166 | See assignment table |
| 20 | *unused* | 0 | |

### Bytes 21-30: Pan Control

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 21 | Pan Mode | 0-3 | See table below |
| 22 | Pan Control Range | 0-99 | Stereo spread |
| 23 | Pan Control Assign | 0-2 | LFO, Velocity, or Key |
| 24 | Pan EG Rate 1 | 0-99 | |
| 25 | Pan EG Rate 2 | 0-99 | |
| 26 | Pan EG Rate 3 | 0-99 | |
| 27 | Pan EG Rate 4 | 0-99 | |
| 28 | Pan EG Level 1 | 0-99 | 50=center |
| 29 | Pan EG Level 2 | 0-99 | |
| 30 | Pan EG Level 3 | 0-99 | |

### Byte 31: Pan EG Level 4

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 31 | Pan EG Level 4 | 0-99 | Final pan position |

### Bytes 32-50: Performance Name

| Offset | Parameter | Description |
|--------|-----------|-------------|
| 32-50 | Performance Name | 20 ASCII characters (space-padded) |

**Note:** DX7II uses 20-character performance names.

---

## Parameter Value Tables

### Voice Mode (Offset 0)

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Single | One voice only (Voice A) |
| 1 | Dual | Two voices layered |
| 2 | Split | Voice A below split, Voice B above |

### Microtuning Table Select (Offset 3)

| Value | Table |
|-------|-------|
| 0 | Equal Temperament (standard) |
| 1 | Pure Major |
| 2 | Pure Minor |
| 3 | Mean Tone |
| 4 | Pythagorean |
| 5 | Werckmeister |
| 6 | Kirnberger |
| 7 | Vallotti & Young |
| 8-10 | Reserved |
| 11 | User Tuning 1 |
| 12 | User Tuning 2 |
| 13-74 | Cartridge tunings (if available) |

### Microtuning Switch (Offset 5)

| Value | Effect |
|-------|--------|
| 0 | Off (both voices use equal temperament) |
| 1 | Voice A only |
| 2 | Voice B only |
| 3 | Both voices |

### Footswitch Mode (Offset 11)

| Value | Mode | Function |
|-------|------|----------|
| 0 | Sustain | Hold notes (damper pedal) |
| 1 | Portamento | Toggle portamento on/off |
| 2 | Hold | Sostenuto |
| 3 | Soft | Reduce volume/velocity |

### Pan Mode (Offset 21)

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Off | No panning |
| 1 | Fixed | Static stereo position |
| 2 | LFO | Pan controlled by LFO |
| 3 | EG | Pan controlled by envelope |

### Pan Control Assign (Offset 23)

| Value | Source | Description |
|-------|--------|-------------|
| 0 | LFO | Auto-pan using LFO |
| 1 | Velocity | Note velocity controls pan |
| 2 | Key | Note number controls pan |

### Volume Balance (Offset 15)

| Value | Effect |
|-------|--------|
| 0 | Voice A only |
| 50 | Equal balance |
| 99 | Voice B only |

### Note Shift (Offsets 13-14)

| Value | Shift |
|-------|-------|
| 0 | -24 semitones (2 octaves down) |
| 24 | No shift |
| 48 | +24 semitones (2 octaves up) |

### Continuous Slider Parameter Assign (Offset 19)

This byte encodes both CS1 and CS2 assignments:

| Value Range | Assignment |
|-------------|------------|
| 0-5 | OP1-OP6 Output Level |
| 6-11 | OP1-OP6 EG Rate |
| 12-17 | OP1-OP6 EG Bias |
| 18 | Pitch EG Rate |
| 19 | Pitch EG Bias |
| 20 | Algorithm |
| 21 | Feedback |
| 22 | LFO Speed |
| 23 | LFO PMD |
| 24 | LFO AMD |
| 25 | Pitch Bend |
| ... | (additional mappings) |

---

## C Structure Definition

```c
typedef struct {
    // Core parameters (0-16)
    uint8_t voice_mode;         // 0: 0-2
    uint8_t voice_num_a;        // 1: 0-63
    uint8_t voice_num_b;        // 2: 0-63
    uint8_t microtune_table;    // 3: 0-74
    uint8_t microtune_key;      // 4: 0-11
    uint8_t microtune_switch;   // 5: 0-3
    uint8_t dual_detune;        // 6: 0-7
    uint8_t split_point;        // 7: 0-127
    uint8_t eg_forced_damp;     // 8: 0-1
    uint8_t sustain_fs;         // 9: 0-2
    uint8_t fs_assign;          // 10: 0-2
    uint8_t fs_mode;            // 11: 0-3
    uint8_t soft_pedal_range;   // 12: 0-99
    uint8_t note_shift_a;       // 13: 0-48
    uint8_t note_shift_b;       // 14: 0-48
    uint8_t volume_balance;     // 15: 0-99
    uint8_t total_volume;       // 16: 0-99
    
    // Slider assignments (17-20)
    uint8_t cs1_target;         // 17: 0-2
    uint8_t cs2_target;         // 18: 0-2
    uint8_t cs_param_assign;    // 19: Combined assignment
    uint8_t unused;             // 20
    
    // Pan control (21-31)
    uint8_t pan_mode;           // 21: 0-3
    uint8_t pan_range;          // 22: 0-99
    uint8_t pan_assign;         // 23: 0-2
    uint8_t pan_eg_rate[4];     // 24-27: 0-99
    uint8_t pan_eg_level[4];    // 28-31: 0-99
    
    // Name (32-50)
    char name[20];              // 20 ASCII characters
    
} PMEM_Performance;  // 51 bytes

typedef struct {
    char classification[10];    // Bank classification name
    PMEM_Performance perf[32];  // 32 performances
} PMEM_Bank;  // 1642 bytes
```

---

## Default Performance Values

```c
PMEM_Performance default_perf = {
    .voice_mode = 0,          // Single
    .voice_num_a = 0,
    .voice_num_b = 0,
    .microtune_table = 0,     // Equal temperament
    .microtune_key = 0,       // C
    .microtune_switch = 0,    // Off
    .dual_detune = 0,
    .split_point = 60,        // Middle C
    .eg_forced_damp = 0,
    .sustain_fs = 2,          // Both
    .fs_assign = 2,           // Both
    .fs_mode = 0,             // Sustain
    .soft_pedal_range = 50,
    .note_shift_a = 24,       // No shift
    .note_shift_b = 24,       // No shift
    .volume_balance = 50,     // Center
    .total_volume = 99,       // Max
    .cs1_target = 2,          // Both
    .cs2_target = 2,          // Both
    .cs_param_assign = 0,
    .unused = 0,
    .pan_mode = 0,            // Off
    .pan_range = 0,
    .pan_assign = 0,
    .pan_eg_rate = {50, 50, 50, 50},
    .pan_eg_level = {50, 50, 50, 50},
    .name = "INIT PERFORMANCE    "
};
```

---

## Voice Bank Selection

The DX7II has 64 internal voices (banks A and B of 32 each). Voice numbers in PMEM refer to internal voices:
- 0-31: Voice bank A
- 32-63: Voice bank B (if available)

Cartridge voices require bank selection via a separate SysEx message.

---

## Related Formats

- [VCED.md](VCED.md) - DX7 voice format
- [ACED.md](ACED.md) - DX7II voice extensions
- [VMEM.md](VMEM.md) - 32-voice bank format
- [SysEx-Common.md](SysEx-Common.md) - Checksum calculation
