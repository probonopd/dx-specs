# VCED - Voice Edit Buffer Format

> **Source:** YamahaSynthFileFormats (DerekCook), Dexed, Original DX7 Data Format Sheet
> **Applies to:** DX7, DX7II, DX7IID, DX7IIFD, DX7s
> **Total Size:** 155 bytes (unpacked)
> **SysEx Format ID:** 0x00

## Overview

VCED (Voice Edit buffer Data) is the unpacked single-voice format used for:
- Real-time parameter editing via SysEx
- Single voice dumps between devices
- Internal voice editing representation

For 32-voice bulk storage/transfer, see [VMEM.md](VMEM.md) which uses a packed format.

---

## SysEx Message Structure

```
Byte   Value     Description
----   -----     -----------
0      F0        SysEx Start
1      43        Yamaha Manufacturer ID
2      0n        Sub-status (0=bulk dump) + Device Number (n=0-15)
3      00        Format ID: VCED
4      01        Byte Count MSB (155 = 0x009B)
5      1B        Byte Count LSB
6-160  [data]    155 bytes of voice data
161    [cs]      Checksum
162    F7        SysEx End
```

**Total SysEx Message Size:** 163 bytes

---

## Voice Data Structure (155 bytes)

### Memory Layout

| Offset | Size | Description |
|--------|------|-------------|
| 0-20 | 21 | Operator 6 (OP6) |
| 21-41 | 21 | Operator 5 (OP5) |
| 42-62 | 21 | Operator 4 (OP4) |
| 63-83 | 21 | Operator 3 (OP3) |
| 84-104 | 21 | Operator 2 (OP2) |
| 105-125 | 21 | Operator 1 (OP1) |
| 126-144 | 19 | Voice Common Parameters |
| 145-154 | 10 | Voice Name (ASCII) |

**Note:** Operators are stored in reverse order (OP6 first, OP1 last).

---

## Operator Data Block (21 bytes each)

Each operator uses identical structure:

| Offset | Parameter | Range | Bits | Description |
|--------|-----------|-------|------|-------------|
| 0 | EG Rate 1 | 0-99 | 7 | Attack rate |
| 1 | EG Rate 2 | 0-99 | 7 | Decay 1 rate |
| 2 | EG Rate 3 | 0-99 | 7 | Decay 2 rate |
| 3 | EG Rate 4 | 0-99 | 7 | Release rate |
| 4 | EG Level 1 | 0-99 | 7 | Attack level |
| 5 | EG Level 2 | 0-99 | 7 | Decay 1 level |
| 6 | EG Level 3 | 0-99 | 7 | Sustain level |
| 7 | EG Level 4 | 0-99 | 7 | Release level (usually 0) |
| 8 | Level Scale Break Point | 0-99 | 7 | See note below |
| 9 | Level Scale Left Depth | 0-99 | 7 | Left side scaling amount |
| 10 | Level Scale Right Depth | 0-99 | 7 | Right side scaling amount |
| 11 | Level Scale Left Curve | 0-3 | 2 | See curve types |
| 12 | Level Scale Right Curve | 0-3 | 2 | See curve types |
| 13 | Rate Scaling | 0-7 | 3 | EG rate vs. key position |
| 14 | Amplitude Mod Sensitivity | 0-3 | 2 | LFO AM response |
| 15 | Key Velocity Sensitivity | 0-7 | 3 | Velocity → level response |
| 16 | Output Level | 0-99 | 7 | Operator volume |
| 17 | Oscillator Mode | 0-1 | 1 | 0=Ratio, 1=Fixed |
| 18 | Frequency Coarse | 0-31 | 5 | See frequency tables |
| 19 | Frequency Fine | 0-99 | 7 | Fine frequency adjust |
| 20 | Detune | 0-14 | 4 | Center=7, range ±7 |

### Level Scale Break Point

The break point value maps to MIDI notes:
- **Value 0** = A-1 (MIDI note 21)
- **Value 39** = C3 (MIDI note 60, Middle C)
- **Value 99** = C8 (MIDI note 120)

**Formula:** `midi_note = breakpoint_value + 21`

### Level Scale Curve Types

| Value | Type | Behavior |
|-------|------|----------|
| 0 | -LIN | Linear decrease away from break point |
| 1 | -EXP | Exponential decrease away from break point |
| 2 | +EXP | Exponential increase away from break point |
| 3 | +LIN | Linear increase away from break point |

### Frequency Mode = Ratio (0)

| Coarse | Ratio | Fine 0 | Fine 50 | Fine 99 |
|--------|-------|--------|---------|---------|
| 0 | 0.50 | 0.50 | 0.75 | 0.99 |
| 1 | 1.00 | 1.00 | 1.50 | 1.99 |
| 2 | 2.00 | 2.00 | 2.50 | 2.99 |
| ... | ... | ... | ... | ... |
| 31 | 31.00 | 31.00 | 31.50 | 31.99 |

**Formula (Ratio Mode):**
```
frequency = note_freq × coarse_ratio × (1 + fine/100)
where coarse_ratio = 0.5 if coarse=0, else coarse
```

### Frequency Mode = Fixed (1)

Fixed frequency is calculated differently. The coarse value determines the decade:

| Coarse | Base Hz | With Fine 0 | With Fine 99 |
|--------|---------|-------------|--------------|
| 0 | 1 | 1.000 Hz | 9.772 Hz |
| 1 | 10 | 10.00 Hz | 97.72 Hz |
| 2 | 100 | 100.0 Hz | 977.2 Hz |
| 3 | 1000 | 1000 Hz | 9772 Hz |
| 4-7 | repeat pattern with different ranges |

### Detune

| Value | Signed | Approximate Cents (A4=440Hz) |
|-------|--------|------------------------------|
| 0 | -7 | -14.5 |
| 3 | -4 | -8.3 |
| 7 | 0 | 0 (center) |
| 11 | +4 | +8.3 |
| 14 | +7 | +14.5 |

**Note:** Detune amount varies with pitch - more cents at lower notes.

---

## Voice Common Parameters (19 bytes)

| Offset | Parameter | Range | Description |
|--------|-----------|-------|-------------|
| 126 | Pitch EG Rate 1 | 0-99 | Pitch envelope attack rate |
| 127 | Pitch EG Rate 2 | 0-99 | Pitch envelope decay 1 rate |
| 128 | Pitch EG Rate 3 | 0-99 | Pitch envelope decay 2 rate |
| 129 | Pitch EG Rate 4 | 0-99 | Pitch envelope release rate |
| 130 | Pitch EG Level 1 | 0-99 | 50=no shift, 0=max down, 99=max up |
| 131 | Pitch EG Level 2 | 0-99 | |
| 132 | Pitch EG Level 3 | 0-99 | |
| 133 | Pitch EG Level 4 | 0-99 | |
| 134 | Algorithm | 0-31 | Algorithm selection (display as 1-32) |
| 135 | Feedback | 0-7 | Self-modulation amount |
| 136 | Oscillator Key Sync | 0-1 | 0=off, 1=on (reset phase on note) |
| 137 | LFO Speed | 0-99 | See LFO speed table |
| 138 | LFO Delay | 0-99 | Time before LFO reaches full depth |
| 139 | LFO Pitch Mod Depth | 0-99 | Vibrato amount |
| 140 | LFO Amp Mod Depth | 0-99 | Tremolo amount |
| 141 | LFO Key Sync | 0-1 | 0=free run, 1=reset on note |
| 142 | LFO Waveform | 0-5 | See waveform table |
| 143 | Pitch Mod Sensitivity | 0-7 | Scales vibrato effect |
| 144 | Transpose | 0-48 | 24=C3 (no transpose), ±24 semitones |

### LFO Waveforms

| Value | Waveform |
|-------|----------|
| 0 | Triangle |
| 1 | Saw Down |
| 2 | Saw Up |
| 3 | Square |
| 4 | Sine |
| 5 | Sample & Hold |

### Algorithm

Value 0-31 corresponds to algorithms 1-32. For algorithm diagrams, see [07-Algorithms.md](../07-Algorithms.md).

---

## Voice Name (10 bytes)

| Offset | Description |
|--------|-------------|
| 145-154 | 10 ASCII characters, space-padded (0x20) |

Valid characters: ASCII 32-127 (printable characters).

---

## Parameter Numbers (for MIDI Parameter Change)

When using SysEx Parameter Change messages (substatus 0x10), parameter numbers are:

| Parameter # | Description |
|-------------|-------------|
| 0-20 | OP6 parameters (same order as above) |
| 21-41 | OP5 parameters |
| 42-62 | OP4 parameters |
| 63-83 | OP3 parameters |
| 84-104 | OP2 parameters |
| 105-125 | OP1 parameters |
| 126-144 | Common parameters |
| 145-154 | Name characters |
| 155 | Operator On/Off (not stored, edit mode only) |

---

## C Structure Definition

```c
typedef struct {
    uint8_t eg_rate[4];           // 0-3: EG rates 1-4
    uint8_t eg_level[4];          // 4-7: EG levels 1-4
    uint8_t level_scale_bp;       // 8: Break point (0-99)
    uint8_t level_scale_ld;       // 9: Left depth (0-99)
    uint8_t level_scale_rd;       // 10: Right depth (0-99)
    uint8_t level_scale_lc;       // 11: Left curve (0-3)
    uint8_t level_scale_rc;       // 12: Right curve (0-3)
    uint8_t rate_scaling;         // 13: Rate scaling (0-7)
    uint8_t amp_mod_sens;         // 14: AMS (0-3)
    uint8_t key_vel_sens;         // 15: KVS (0-7)
    uint8_t output_level;         // 16: Level (0-99)
    uint8_t osc_mode;             // 17: 0=ratio, 1=fixed
    uint8_t freq_coarse;          // 18: Coarse (0-31)
    uint8_t freq_fine;            // 19: Fine (0-99)
    uint8_t detune;               // 20: Detune (0-14, center=7)
} VCED_Operator;  // 21 bytes

typedef struct {
    VCED_Operator op[6];          // 0-125: Operators 6,5,4,3,2,1
    uint8_t pitch_eg_rate[4];     // 126-129
    uint8_t pitch_eg_level[4];    // 130-133
    uint8_t algorithm;            // 134: Algorithm (0-31)
    uint8_t feedback;             // 135: Feedback (0-7)
    uint8_t osc_key_sync;         // 136: Osc sync (0-1)
    uint8_t lfo_speed;            // 137: LFO speed (0-99)
    uint8_t lfo_delay;            // 138: LFO delay (0-99)
    uint8_t lfo_pmd;              // 139: Pitch mod depth (0-99)
    uint8_t lfo_amd;              // 140: Amp mod depth (0-99)
    uint8_t lfo_key_sync;         // 141: LFO sync (0-1)
    uint8_t lfo_wave;             // 142: Waveform (0-5)
    uint8_t pms;                  // 143: Pitch mod sens (0-7)
    uint8_t transpose;            // 144: Transpose (0-48)
    char name[10];                // 145-154: Voice name
} VCED_Voice;  // 155 bytes
```

---

## Validation Rules

When parsing VCED data, validate these constraints:

| Parameter | Valid Range | Notes |
|-----------|-------------|-------|
| EG Rates | 0-99 | |
| EG Levels | 0-99 | |
| Break Point | 0-99 | MIDI note 21-120 |
| Scale Depths | 0-99 | |
| Scale Curves | 0-3 | |
| Rate Scaling | 0-7 | |
| AMS | 0-3 | |
| KVS | 0-7 | |
| Output Level | 0-99 | |
| Osc Mode | 0-1 | |
| Freq Coarse | 0-31 | |
| Freq Fine | 0-99 | |
| Detune | 0-14 | |
| Algorithm | 0-31 | Display as 1-32 |
| Feedback | 0-7 | |
| Osc Key Sync | 0-1 | |
| LFO Speed | 0-99 | |
| LFO Delay | 0-99 | |
| LFO PMD/AMD | 0-99 | |
| LFO Key Sync | 0-1 | |
| LFO Wave | 0-5 | |
| PMS | 0-7 | |
| Transpose | 0-48 | 24=no transpose |
| Name chars | 32-127 | ASCII printable |

---

## Related Formats

- [VMEM.md](VMEM.md) - Packed 32-voice format
- [ACED.md](ACED.md) - DX7II voice extensions
- [SysEx-Common.md](SysEx-Common.md) - Checksum calculation
