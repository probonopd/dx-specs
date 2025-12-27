# VMEM - Voice Memory Packed Format

> **Source:** YamahaSynthFileFormats (DerekCook), Dexed, Original DX7 Data Format Sheet
> **Applies to:** DX7, DX7II, DX7IID, DX7IIFD, DX7s
> **Size per Voice:** 128 bytes (packed)
> **Total Bulk Size:** 4096 bytes (32 voices)
> **SysEx Format ID:** 0x09

## Overview

VMEM (Voice MEMory) is the packed format used for:
- 32-voice bulk dumps (cartridge/bank transfer)
- .syx patch bank files
- Efficient storage (128 bytes vs 155 bytes unpacked)

The packing combines multiple small parameters into single bytes using bit fields.

---

## SysEx Message Structure (32-Voice Bulk)

```
Byte    Value     Description
----    -----     -----------
0       F0        SysEx Start
1       43        Yamaha Manufacturer ID
2       0n        Sub-status (0=bulk dump) + Device Number (n=0-15)
3       09        Format ID: VMEM (32 voices)
4       20        Byte Count MSB (4096 = 0x1000)
5       00        Byte Count LSB
6-4101  [data]    4096 bytes (32 × 128 bytes)
4102    [cs]      Checksum
4103    F7        SysEx End
```

**Total SysEx Message Size:** 4104 bytes

---

## Packed Voice Structure (128 bytes each)

### Memory Layout

| Offset | Size | Description |
|--------|------|-------------|
| 0-16 | 17 | Operator 6 (OP6) |
| 17-33 | 17 | Operator 5 (OP5) |
| 34-50 | 17 | Operator 4 (OP4) |
| 51-67 | 17 | Operator 3 (OP3) |
| 68-84 | 17 | Operator 2 (OP2) |
| 85-101 | 17 | Operator 1 (OP1) |
| 102-117 | 16 | Voice Common Parameters |
| 118-127 | 10 | Voice Name (ASCII) |

---

## Packed Operator Data (17 bytes each)

| Offset | Bits | Parameter | Range |
|--------|------|-----------|-------|
| 0 | 7:0 | EG Rate 1 | 0-99 |
| 1 | 7:0 | EG Rate 2 | 0-99 |
| 2 | 7:0 | EG Rate 3 | 0-99 |
| 3 | 7:0 | EG Rate 4 | 0-99 |
| 4 | 7:0 | EG Level 1 | 0-99 |
| 5 | 7:0 | EG Level 2 | 0-99 |
| 6 | 7:0 | EG Level 3 | 0-99 |
| 7 | 7:0 | EG Level 4 | 0-99 |
| 8 | 7:0 | Level Scale Break Point | 0-99 |
| 9 | 7:0 | Level Scale Left Depth | 0-99 |
| 10 | 7:0 | Level Scale Right Depth | 0-99 |
| **11** | 1:0 | Level Scale Left Curve | 0-3 |
| | 3:2 | Level Scale Right Curve | 0-3 |
| | 7:4 | *unused* | 0 |
| **12** | 2:0 | Rate Scaling | 0-7 |
| | 6:3 | Detune | 0-14 |
| | 7 | *unused* | 0 |
| **13** | 1:0 | Amp Mod Sensitivity | 0-3 |
| | 4:2 | Key Velocity Sensitivity | 0-7 |
| | 7:5 | *unused* | 0 |
| 14 | 7:0 | Output Level | 0-99 |
| **15** | 0 | Oscillator Mode | 0-1 |
| | 5:1 | Frequency Coarse | 0-31 |
| | 7:6 | *unused* | 0 |
| 16 | 7:0 | Frequency Fine | 0-99 |

### Byte 11 Bit Layout (Curves)

```
Bit:     7   6   5   4   3   2   1   0
         └───────────┘   └───┘   └───┘
           unused        RC       LC
```

**Packing:** `byte11 = (left_curve & 0x03) | ((right_curve & 0x03) << 2)`

**Unpacking:**
```c
left_curve  = byte11 & 0x03;
right_curve = (byte11 >> 2) & 0x03;
```

### Byte 12 Bit Layout (Rate Scaling + Detune)

```
Bit:     7   6   5   4   3   2   1   0
         │   └───────────────┘   └───┘
       unused     Detune          RS
```

**Packing:** `byte12 = (rate_scaling & 0x07) | ((detune & 0x0F) << 3)`

**Unpacking:**
```c
rate_scaling = byte12 & 0x07;
detune       = (byte12 >> 3) & 0x0F;
```

### Byte 13 Bit Layout (AMS + KVS)

```
Bit:     7   6   5   4   3   2   1   0
         └───────┘   └───────┘   └───┘
           unused       KVS       AMS
```

**Packing:** `byte13 = (ams & 0x03) | ((kvs & 0x07) << 2)`

**Unpacking:**
```c
ams = byte13 & 0x03;
kvs = (byte13 >> 2) & 0x07;
```

### Byte 15 Bit Layout (Mode + Coarse)

```
Bit:     7   6   5   4   3   2   1   0
         └───┘   └───────────────┘   │
        unused   Frequency Coarse  Mode
```

**Packing:** `byte15 = (osc_mode & 0x01) | ((freq_coarse & 0x1F) << 1)`

**Unpacking:**
```c
osc_mode    = byte15 & 0x01;
freq_coarse = (byte15 >> 1) & 0x1F;
```

---

## Packed Voice Common (16 bytes)

| Offset | Bits | Parameter | Range |
|--------|------|-----------|-------|
| 102 | 7:0 | Pitch EG Rate 1 | 0-99 |
| 103 | 7:0 | Pitch EG Rate 2 | 0-99 |
| 104 | 7:0 | Pitch EG Rate 3 | 0-99 |
| 105 | 7:0 | Pitch EG Rate 4 | 0-99 |
| 106 | 7:0 | Pitch EG Level 1 | 0-99 |
| 107 | 7:0 | Pitch EG Level 2 | 0-99 |
| 108 | 7:0 | Pitch EG Level 3 | 0-99 |
| 109 | 7:0 | Pitch EG Level 4 | 0-99 |
| **110** | 4:0 | Algorithm | 0-31 |
| | 7:5 | *unused* | 0 |
| **111** | 2:0 | Feedback | 0-7 |
| | 3 | Oscillator Key Sync | 0-1 |
| | 7:4 | *unused* | 0 |
| 112 | 7:0 | LFO Speed | 0-99 |
| 113 | 7:0 | LFO Delay | 0-99 |
| 114 | 7:0 | LFO Pitch Mod Depth | 0-99 |
| 115 | 7:0 | LFO Amp Mod Depth | 0-99 |
| **116** | 0 | LFO Key Sync | 0-1 |
| | 3:1 | LFO Waveform | 0-5 |
| | 6:4 | Pitch Mod Sensitivity | 0-7 |
| | 7 | *unused* | 0 |
| 117 | 7:0 | Transpose | 0-48 |

### Byte 110 Bit Layout (Algorithm)

```
Bit:     7   6   5   4   3   2   1   0
         └───────┘   └───────────────┘
          unused        Algorithm
```

**Packing:** `byte110 = algorithm & 0x1F`

### Byte 111 Bit Layout (Feedback + Sync)

```
Bit:     7   6   5   4   3   2   1   0
         └───────────┘   │   └───────┘
            unused     Sync  Feedback
```

**Packing:** `byte111 = (feedback & 0x07) | ((osc_sync & 0x01) << 3)`

**Unpacking:**
```c
feedback = byte111 & 0x07;
osc_sync = (byte111 >> 3) & 0x01;
```

### Byte 116 Bit Layout (LFO Settings)

```
Bit:     7   6   5   4   3   2   1   0
         │   └───────┘   └───────┘   │
       unused   PMS       Wave     Sync
```

**Packing:** `byte116 = (lfo_sync & 0x01) | ((lfo_wave & 0x07) << 1) | ((pms & 0x07) << 4)`

**Unpacking:**
```c
lfo_sync = byte116 & 0x01;
lfo_wave = (byte116 >> 1) & 0x07;
pms      = (byte116 >> 4) & 0x07;
```

---

## Voice Name (10 bytes)

| Offset | Description |
|--------|-------------|
| 118-127 | 10 ASCII characters, space-padded (0x20) |

---

## VMEM ↔ VCED Conversion

### Pack VCED to VMEM (per operator)

```c
void pack_operator(const VCED_Operator* src, uint8_t* dest) {
    // Direct copies
    memcpy(dest, src->eg_rate, 4);      // bytes 0-3
    memcpy(dest + 4, src->eg_level, 4); // bytes 4-7
    dest[8]  = src->level_scale_bp;
    dest[9]  = src->level_scale_ld;
    dest[10] = src->level_scale_rd;
    
    // Packed bytes
    dest[11] = (src->level_scale_lc & 0x03) | 
               ((src->level_scale_rc & 0x03) << 2);
    dest[12] = (src->rate_scaling & 0x07) | 
               ((src->detune & 0x0F) << 3);
    dest[13] = (src->amp_mod_sens & 0x03) | 
               ((src->key_vel_sens & 0x07) << 2);
    dest[14] = src->output_level;
    dest[15] = (src->osc_mode & 0x01) | 
               ((src->freq_coarse & 0x1F) << 1);
    dest[16] = src->freq_fine;
}
```

### Unpack VMEM to VCED (per operator)

```c
void unpack_operator(const uint8_t* src, VCED_Operator* dest) {
    // Direct copies
    memcpy(dest->eg_rate, src, 4);
    memcpy(dest->eg_level, src + 4, 4);
    dest->level_scale_bp = src[8];
    dest->level_scale_ld = src[9];
    dest->level_scale_rd = src[10];
    
    // Unpacked bytes
    dest->level_scale_lc = src[11] & 0x03;
    dest->level_scale_rc = (src[11] >> 2) & 0x03;
    dest->rate_scaling   = src[12] & 0x07;
    dest->detune         = (src[12] >> 3) & 0x0F;
    dest->amp_mod_sens   = src[13] & 0x03;
    dest->key_vel_sens   = (src[13] >> 2) & 0x07;
    dest->output_level   = src[14];
    dest->osc_mode       = src[15] & 0x01;
    dest->freq_coarse    = (src[15] >> 1) & 0x1F;
    dest->freq_fine      = src[16];
}
```

### Pack Voice Common

```c
void pack_common(const VCED_Voice* src, uint8_t* dest) {
    // dest points to offset 102 in VMEM
    memcpy(dest, src->pitch_eg_rate, 4);   // 102-105
    memcpy(dest + 4, src->pitch_eg_level, 4); // 106-109
    
    dest[8]  = src->algorithm & 0x1F;  // 110
    dest[9]  = (src->feedback & 0x07) | 
               ((src->osc_key_sync & 0x01) << 3); // 111
    dest[10] = src->lfo_speed;  // 112
    dest[11] = src->lfo_delay;  // 113
    dest[12] = src->lfo_pmd;    // 114
    dest[13] = src->lfo_amd;    // 115
    dest[14] = (src->lfo_key_sync & 0x01) | 
               ((src->lfo_wave & 0x07) << 1) | 
               ((src->pms & 0x07) << 4); // 116
    dest[15] = src->transpose;  // 117
    
    memcpy(dest + 16, src->name, 10); // 118-127
}
```

---

## C Structure Definition

```c
typedef struct {
    uint8_t eg_rate[4];       // 0-3
    uint8_t eg_level[4];      // 4-7
    uint8_t level_scale_bp;   // 8
    uint8_t level_scale_ld;   // 9
    uint8_t level_scale_rd;   // 10
    uint8_t curves_packed;    // 11: LC[1:0] | RC[3:2]
    uint8_t rs_det_packed;    // 12: RS[2:0] | DET[6:3]
    uint8_t ams_kvs_packed;   // 13: AMS[1:0] | KVS[4:2]
    uint8_t output_level;     // 14
    uint8_t mode_coarse;      // 15: MODE[0] | COARSE[5:1]
    uint8_t freq_fine;        // 16
} VMEM_Operator;  // 17 bytes

typedef struct {
    uint8_t pitch_eg_rate[4];  // 0-3 (offset 102)
    uint8_t pitch_eg_level[4]; // 4-7 (offset 106)
    uint8_t algorithm_packed;  // 8 (offset 110): ALG[4:0]
    uint8_t fb_sync_packed;    // 9 (offset 111): FB[2:0] | SYNC[3]
    uint8_t lfo_speed;         // 10 (offset 112)
    uint8_t lfo_delay;         // 11 (offset 113)
    uint8_t lfo_pmd;           // 12 (offset 114)
    uint8_t lfo_amd;           // 13 (offset 115)
    uint8_t lfo_packed;        // 14 (offset 116): SYNC[0] | WAVE[3:1] | PMS[6:4]
    uint8_t transpose;         // 15 (offset 117)
} VMEM_Common;  // 16 bytes

typedef struct {
    VMEM_Operator op[6];       // 0-101: Operators 6,5,4,3,2,1
    VMEM_Common common;        // 102-117
    char name[10];             // 118-127
} VMEM_Voice;  // 128 bytes

typedef struct {
    VMEM_Voice voices[32];     // 4096 bytes total
} VMEM_Bank;
```

---

## File Formats

### Standard .syx File

A 32-voice bank as a .syx file:

| Offset | Size | Content |
|--------|------|---------|
| 0 | 4104 | Complete VMEM SysEx message |

**File Size:** 4104 bytes exactly

### Headerless Bulk Data

Some tools store raw VMEM data without SysEx wrapper:

| Offset | Size | Content |
|--------|------|---------|
| 0 | 4096 | Raw 32 × 128 byte voice data |

**File Size:** 4096 bytes exactly

---

## Related Formats

- [VCED.md](VCED.md) - Unpacked single voice format
- [ACED.md](ACED.md) - DX7II voice extensions (must be sent with VMEM for DX7II)
- [AMEM.md](AMEM.md) - DX7II packed ACED bulk format
- [SysEx-Common.md](SysEx-Common.md) - Checksum calculation
