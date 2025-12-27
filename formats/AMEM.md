# AMEM - DX7II Additional Voice Data (Packed)

> **Source:** YamahaSynthFileFormats (DerekCook), DX7II Service Manual
> **Applies to:** DX7II, DX7IID, DX7IIFD only (NOT original DX7)
> **Size per Voice:** 35 bytes (packed)
> **Total Bulk Size:** 1120 bytes (32 voices)
> **SysEx Format ID:** 0x06

## Overview

AMEM (Accessory MEMory) is the packed format for DX7II additional voice parameters. It corresponds to ACED but with bit-packed fields for efficient storage.

**IMPORTANT:** When transferring complete voices to a DX7II:
1. Send VMEM (32 packed DX7 voices) - Format ID 0x09
2. Send AMEM (32 packed DX7II extensions) - Format ID 0x06

Both must be sent for complete voice transfer.

---

## SysEx Message Structure (32-Voice Bulk)

```
Byte     Value     Description
----     -----     -----------
0        F0        SysEx Start
1        43        Yamaha Manufacturer ID
2        0n        Sub-status (0=bulk dump) + Device Number (n=0-15)
3        06        Format ID: AMEM
4        08        Byte Count MSB (1120 = 0x0460)
5        60        Byte Count LSB
6-1125   [data]    1120 bytes (32 × 35 bytes)
1126     [cs]      Checksum
1127     F7        SysEx End
```

**Total SysEx Message Size:** 1128 bytes

---

## Packed Voice Structure (35 bytes each)

### Byte 0: Operator Scaling Modes

```
Bit:   7   6   5   4   3   2   1   0
       └───┘   │   │   │   │   │   │
      unused OP1 OP2 OP3 OP4 OP5 OP6
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 0 | OP6 Scaling Mode | 0-1 |
| 1 | OP5 Scaling Mode | 0-1 |
| 2 | OP4 Scaling Mode | 0-1 |
| 3 | OP3 Scaling Mode | 0-1 |
| 4 | OP2 Scaling Mode | 0-1 |
| 5 | OP1 Scaling Mode | 0-1 |
| 7:6 | *unused* | 0 |

### Byte 1: OP6 & OP5 AM Sensitivity

```
Bit:   7   6   5   4   3   2   1   0
       └───┘   └───────┘   └───────┘
      unused   OP5 AMS     OP6 AMS
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 2:0 | OP6 AM Sensitivity | 0-7 |
| 5:3 | OP5 AM Sensitivity | 0-7 |
| 7:6 | *unused* | 0 |

### Byte 2: OP4 & OP3 AM Sensitivity

| Bits | Parameter | Range |
|------|-----------|-------|
| 2:0 | OP4 AM Sensitivity | 0-7 |
| 5:3 | OP3 AM Sensitivity | 0-7 |
| 7:6 | *unused* | 0 |

### Byte 3: OP2 & OP1 AM Sensitivity

| Bits | Parameter | Range |
|------|-----------|-------|
| 2:0 | OP2 AM Sensitivity | 0-7 |
| 5:3 | OP1 AM Sensitivity | 0-7 |
| 7:6 | *unused* | 0 |

### Byte 4: PEG Range, LFO Trigger, PEG Velocity, Random Pitch

```
Bit:   7   6   5   4   3   2   1   0
       │   └───────────┘   │   └───┘
    unused  Random Pitch  LFO  PEG Range
                        Trigger
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 1:0 | Pitch EG Range | 0-3 |
| 2 | LFO Key Trigger | 0-1 |
| 3 | Pitch EG Velocity Sensitivity | 0-1 (bit only!) |
| 6:4 | Random Pitch Fluctuation | 0-7 |
| 7 | *unused* | 0 |

**Note:** In AMEM, Pitch EG Velocity is reduced to 1 bit. Full 0-7 range only in ACED.

### Byte 5: Voice Mode & Pitch Bend Range

```
Bit:   7   6   5   4   3   2   1   0
       └───┘   └───────────┘   └───┘
      unused   PB Range      Voice Mode
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 1:0 | Voice Mode | 0-3 |
| 5:2 | Pitch Bend Range | 0-12 |
| 7:6 | *unused* | 0 |

### Byte 6: Pitch Bend Step & Mode

```
Bit:   7   6   5   4   3   2   1   0
       └───┘   └───┘   └───────────┘
      unused  PB Mode   PB Step
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 3:0 | Pitch Bend Step | 0-12 |
| 5:4 | Pitch Bend Mode | 0-3 |
| 7:6 | *unused* | 0 |

### Byte 7: Portamento Mode & Step

```
Bit:   7   6   5   4   3   2   1   0
       └───────┘   └───────────┘   │
         unused    Porta Step    Mode
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 0 | Portamento Mode | 0-1 |
| 4:1 | Portamento Step | 0-12 |
| 7:5 | *unused* | 0 |

### Byte 8: Portamento Time

| Bits | Parameter | Range |
|------|-----------|-------|
| 6:0 | Portamento Time | 0-99 |
| 7 | *unused* | 0 |

### Bytes 9-11: Mod Wheel Routing

| Byte | Parameter | Range |
|------|-----------|-------|
| 9 | MW → Pitch | 0-99 |
| 10 | MW → Amplitude | 0-99 |
| 11 | MW → EG Bias | 0-99 |

### Bytes 12-15: Foot Controller 1 Routing

| Byte | Parameter | Range |
|------|-----------|-------|
| 12 | FC1 → Pitch | 0-99 |
| 13 | FC1 → Amplitude | 0-99 |
| 14 | FC1 → EG Bias | 0-99 |
| 15 | FC1 → Volume | 0-99 |

### Bytes 16-19: Breath Controller Routing

| Byte | Parameter | Range |
|------|-----------|-------|
| 16 | BC → Pitch | 0-99 |
| 17 | BC → Amplitude | 0-99 |
| 18 | BC → EG Bias | 0-99 |
| 19 | BC → Pitch Bias | 0-99 |

### Bytes 20-23: Aftertouch Routing

| Byte | Parameter | Range |
|------|-----------|-------|
| 20 | AT → Pitch | 0-99 |
| 21 | AT → Amplitude | 0-99 |
| 22 | AT → EG Bias | 0-99 |
| 23 | AT → Pitch Bias | 0-99 |

### Byte 24: Pitch EG Rate Scaling

| Bits | Parameter | Range |
|------|-----------|-------|
| 2:0 | PEG Rate Scaling Depth | 0-7 |
| 7:3 | *unused* | 0 |

### Byte 25: Reserved

| Byte | Description |
|------|-------------|
| 25 | Reserved, set to 0 |

### Bytes 26-29: Foot Controller 2 Routing

| Byte | Parameter | Range |
|------|-----------|-------|
| 26 | FC2 → Pitch | 0-99 |
| 27 | FC2 → Amplitude | 0-99 |
| 28 | FC2 → EG Bias | 0-99 |
| 29 | FC2 → Volume | 0-99 |

### Bytes 30-33: MIDI Controller Routing

| Byte | Parameter | Range |
|------|-----------|-------|
| 30 | MIDI Ctrl → Pitch | 0-99 |
| 31 | MIDI Ctrl → Amplitude | 0-99 |
| 32 | MIDI Ctrl → EG Bias | 0-99 |
| 33 | MIDI Ctrl → Volume | 0-99 |

### Byte 34: Unison Detune & Foot Control

```
Bit:   7   6   5   4   3   2   1   0
       └───────────┘   │   └───────┘
          unused     FC?   Unison Detune
```

| Bits | Parameter | Range |
|------|-----------|-------|
| 2:0 | Unison Detune | 0-7 |
| 3 | Foot Control (?) | 0-1 |
| 7:4 | *unused* | 0 |

---

## Pack/Unpack Code

### Pack ACED to AMEM

```c
void pack_aced_to_amem(const ACED_Voice* src, uint8_t* dest) {
    // Byte 0: Operator scaling modes
    dest[0] = (src->op_scaling_mode[5] & 0x01) |        // OP6
              ((src->op_scaling_mode[4] & 0x01) << 1) | // OP5
              ((src->op_scaling_mode[3] & 0x01) << 2) | // OP4
              ((src->op_scaling_mode[2] & 0x01) << 3) | // OP3
              ((src->op_scaling_mode[1] & 0x01) << 4) | // OP2
              ((src->op_scaling_mode[0] & 0x01) << 5);  // OP1
    
    // Bytes 1-3: Operator AM sensitivity (packed pairs)
    dest[1] = (src->op_am_enable[5] & 0x07) |           // OP6
              ((src->op_am_enable[4] & 0x07) << 3);     // OP5
    dest[2] = (src->op_am_enable[3] & 0x07) |           // OP4
              ((src->op_am_enable[2] & 0x07) << 3);     // OP3
    dest[3] = (src->op_am_enable[1] & 0x07) |           // OP2
              ((src->op_am_enable[0] & 0x07) << 3);     // OP1
    
    // Byte 4: PEG Range, LFO trigger, PEG velocity, random pitch
    dest[4] = (src->pitch_eg_range & 0x03) |
              ((src->lfo_key_trigger & 0x01) << 2) |
              ((src->pitch_eg_velocity ? 1 : 0) << 3) |
              ((src->random_pitch & 0x07) << 4);
    
    // Byte 5: Voice mode, PB range
    dest[5] = (src->voice_mode & 0x03) |
              ((src->pb_range & 0x0F) << 2);
    
    // Byte 6: PB step, PB mode
    dest[6] = (src->pb_step & 0x0F) |
              ((src->pb_mode & 0x03) << 4);
    
    // Byte 7: Portamento mode, step
    dest[7] = (src->porta_mode & 0x01) |
              ((src->porta_step & 0x0F) << 1);
    
    // Byte 8: Portamento time
    dest[8] = src->porta_time & 0x7F;
    
    // Bytes 9-11: Mod wheel
    dest[9]  = src->mw_pitch;
    dest[10] = src->mw_amp;
    dest[11] = src->mw_eg_bias;
    
    // Bytes 12-15: FC1
    dest[12] = src->fc1_pitch;
    dest[13] = src->fc1_amp;
    dest[14] = src->fc1_eg_bias;
    dest[15] = src->fc1_volume;
    
    // Bytes 16-19: Breath
    dest[16] = src->bc_pitch;
    dest[17] = src->bc_amp;
    dest[18] = src->bc_eg_bias;
    dest[19] = src->bc_pitch_bias;
    
    // Bytes 20-23: Aftertouch
    dest[20] = src->at_pitch;
    dest[21] = src->at_amp;
    dest[22] = src->at_eg_bias;
    dest[23] = src->at_pitch_bias;
    
    // Byte 24: PEG rate scaling
    dest[24] = src->peg_rate_scaling & 0x07;
    
    // Byte 25: Reserved
    dest[25] = 0;
    
    // Bytes 26-29: FC2
    dest[26] = src->fc2_pitch;
    dest[27] = src->fc2_amp;
    dest[28] = src->fc2_eg_bias;
    dest[29] = src->fc2_volume;
    
    // Bytes 30-33: MIDI controller
    dest[30] = src->midi_ctrl_pitch;
    dest[31] = src->midi_ctrl_amp;
    dest[32] = src->midi_ctrl_eg_bias;
    dest[33] = src->midi_ctrl_volume;
    
    // Byte 34: Unison detune
    dest[34] = src->unison_detune & 0x07;
}
```

### Unpack AMEM to ACED

```c
void unpack_amem_to_aced(const uint8_t* src, ACED_Voice* dest) {
    // Byte 0: Operator scaling modes
    dest->op_scaling_mode[5] = src[0] & 0x01;        // OP6
    dest->op_scaling_mode[4] = (src[0] >> 1) & 0x01; // OP5
    dest->op_scaling_mode[3] = (src[0] >> 2) & 0x01; // OP4
    dest->op_scaling_mode[2] = (src[0] >> 3) & 0x01; // OP3
    dest->op_scaling_mode[1] = (src[0] >> 4) & 0x01; // OP2
    dest->op_scaling_mode[0] = (src[0] >> 5) & 0x01; // OP1
    
    // Bytes 1-3: Operator AM sensitivity
    dest->op_am_enable[5] = src[1] & 0x07;        // OP6
    dest->op_am_enable[4] = (src[1] >> 3) & 0x07; // OP5
    dest->op_am_enable[3] = src[2] & 0x07;        // OP4
    dest->op_am_enable[2] = (src[2] >> 3) & 0x07; // OP3
    dest->op_am_enable[1] = src[3] & 0x07;        // OP2
    dest->op_am_enable[0] = (src[3] >> 3) & 0x07; // OP1
    
    // Byte 4
    dest->pitch_eg_range    = src[4] & 0x03;
    dest->lfo_key_trigger   = (src[4] >> 2) & 0x01;
    dest->pitch_eg_velocity = (src[4] >> 3) & 0x01;  // Only 1 bit in AMEM
    dest->random_pitch      = (src[4] >> 4) & 0x07;
    
    // Byte 5
    dest->voice_mode = src[5] & 0x03;
    dest->pb_range   = (src[5] >> 2) & 0x0F;
    
    // Byte 6
    dest->pb_step = src[6] & 0x0F;
    dest->pb_mode = (src[6] >> 4) & 0x03;
    
    // Byte 7
    dest->porta_mode = src[7] & 0x01;
    dest->porta_step = (src[7] >> 1) & 0x0F;
    
    // Byte 8
    dest->porta_time = src[8] & 0x7F;
    
    // Direct copies for remaining bytes
    dest->mw_pitch   = src[9];
    dest->mw_amp     = src[10];
    dest->mw_eg_bias = src[11];
    
    dest->fc1_pitch   = src[12];
    dest->fc1_amp     = src[13];
    dest->fc1_eg_bias = src[14];
    dest->fc1_volume  = src[15];
    
    dest->bc_pitch      = src[16];
    dest->bc_amp        = src[17];
    dest->bc_eg_bias    = src[18];
    dest->bc_pitch_bias = src[19];
    
    dest->at_pitch      = src[20];
    dest->at_amp        = src[21];
    dest->at_eg_bias    = src[22];
    dest->at_pitch_bias = src[23];
    
    dest->peg_rate_scaling = src[24] & 0x07;
    
    // Reserved bytes 25, 39-63 are skipped
    
    dest->fc2_pitch   = src[26];
    dest->fc2_amp     = src[27];
    dest->fc2_eg_bias = src[28];
    dest->fc2_volume  = src[29];
    
    dest->midi_ctrl_pitch   = src[30];
    dest->midi_ctrl_amp     = src[31];
    dest->midi_ctrl_eg_bias = src[32];
    dest->midi_ctrl_volume  = src[33];
    
    dest->unison_detune = src[34] & 0x07;
}
```

---

## C Structure Definition

```c
typedef struct {
    uint8_t op_scaling_packed;      // 0: All 6 ops in bits 0-5
    uint8_t op_ams_65;              // 1: OP6[2:0], OP5[5:3]
    uint8_t op_ams_43;              // 2: OP4[2:0], OP3[5:3]
    uint8_t op_ams_21;              // 3: OP2[2:0], OP1[5:3]
    uint8_t peg_lfo_random;         // 4: PEG range, LFO trig, PEG vel, random
    uint8_t mode_pb_range;          // 5: Voice mode, PB range
    uint8_t pb_step_mode;           // 6: PB step, PB mode
    uint8_t porta_mode_step;        // 7: Porta mode, step
    uint8_t porta_time;             // 8
    uint8_t mw_pitch;               // 9
    uint8_t mw_amp;                 // 10
    uint8_t mw_eg_bias;             // 11
    uint8_t fc1_pitch;              // 12
    uint8_t fc1_amp;                // 13
    uint8_t fc1_eg_bias;            // 14
    uint8_t fc1_volume;             // 15
    uint8_t bc_pitch;               // 16
    uint8_t bc_amp;                 // 17
    uint8_t bc_eg_bias;             // 18
    uint8_t bc_pitch_bias;          // 19
    uint8_t at_pitch;               // 20
    uint8_t at_amp;                 // 21
    uint8_t at_eg_bias;             // 22
    uint8_t at_pitch_bias;          // 23
    uint8_t peg_rate_scaling;       // 24
    uint8_t reserved;               // 25
    uint8_t fc2_pitch;              // 26
    uint8_t fc2_amp;                // 27
    uint8_t fc2_eg_bias;            // 28
    uint8_t fc2_volume;             // 29
    uint8_t midi_pitch;             // 30
    uint8_t midi_amp;               // 31
    uint8_t midi_eg_bias;           // 32
    uint8_t midi_volume;            // 33
    uint8_t unison_fc;              // 34: Unison detune[2:0], FC[3]
} AMEM_Voice;  // 35 bytes

typedef struct {
    AMEM_Voice voices[32];          // 1120 bytes total
} AMEM_Bank;
```

---

## Related Formats

- [ACED.md](ACED.md) - Unpacked DX7II voice extensions
- [VMEM.md](VMEM.md) - Packed DX7 voices (send together with AMEM)
- [VCED.md](VCED.md) - Unpacked DX7 voice format
- [SysEx-Common.md](SysEx-Common.md) - Checksum calculation
