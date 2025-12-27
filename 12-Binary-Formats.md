# DX7II Data Structures (Binary Format)

> **Note:** All formats verified against Dexed source code (PluginData.cpp, sysex-format.txt)
> and tested for compatibility with original DX7/DX7II hardware.

## Voice Edit Buffer (VCED) - 155 bytes

Complete unpacked single voice format used for SysEx single voice dumps:

```
Offset  Bytes  Description                          Engine Treatment
------  -----  -----------                          ----------------
  0-20    21   Operator 6 data                      See operator block below
 21-41    21   Operator 5 data
 42-62    21   Operator 4 data
 63-83    21   Operator 3 data
 84-104   21   Operator 2 data
105-125   21   Operator 1 data
   126     1   Pitch EG Rate 1 (0-99)               See 06-FM-Engine.md for rate→time
   127     1   Pitch EG Rate 2 (0-99)
   128     1   Pitch EG Rate 3 (0-99)
   129     1   Pitch EG Rate 4 (0-99)
   130     1   Pitch EG Level 1 (0-99)              50 = no pitch shift
   131     1   Pitch EG Level 2 (0-99)              0 = max down, 99 = max up
   132     1   Pitch EG Level 3 (0-99)
   133     1   Pitch EG Level 4 (0-99)
   134     1   Algorithm (0-31)                     Algorithm + 1 for display
   135     1   Feedback (0-7), Osc Sync (bit 3)     See 06-FM-Engine.md
   136     1   LFO Speed (0-99)                     Use lookup table (0.06-27Hz)
   137     1   LFO Delay (0-99)                     Time before LFO ramps to full
   138     1   LFO PMD (0-99)                       Pitch mod depth
   139     1   LFO AMD (0-99)                       Amp mod depth
   140     1   LFO Sync/Wave/PMS packed:
                 bit 0: LFO Sync (0=off, 1=on)
                 bits 1-3: Wave (0-5)
                 bits 4-6: PMS (0-7)                Use pitchmodsenstab[]
   141     1   Transpose (0-48)                     24 = middle C, ±24 semitones
142-151   10   Voice Name (ASCII)                   Space-padded
```

### Operator Data Block (21 bytes each, unpacked VCED)

```
Offset  Description                    Range     Engine Treatment
------  -----------                    -----     ----------------
   0    EG Rate 1                      0-99      Use rate→time formula
   1    EG Rate 2                      0-99
   2    EG Rate 3                      0-99
   3    EG Rate 4                      0-99
   4    EG Level 1                     0-99      Level scaling (0=min, 99=max)
   5    EG Level 2                     0-99
   6    EG Level 3                     0-99
   7    EG Level 4                     0-99      Sustain level (usually 0)
   8    Level Scale Break Point        0-99      MIDI note = value + 21 (A0-C9)
   9    Level Scale Left Depth         0-99      dB attenuation amount
  10    Level Scale Right Depth        0-99      dB attenuation amount
  11    Level Scale Left Curve         0-3       0=-Lin, 1=-Exp, 2=+Exp, 3=+Lin
  12    Level Scale Right Curve        0-3       Same as left curve
  13    Rate Scaling                   0-7       Faster EG for higher notes
  14    Amp Mod Sensitivity            0-3       Use ampmodsenstab[0-3]
  15    Key Velocity Sensitivity       0-7       Use velocity_data[64] table
  16    Output Level                   0-99      Main level control
  17    Osc Mode                       0-1       0=Ratio, 1=Fixed frequency
  18    Osc Frequency Coarse           0-31      Ratio: 0.5,1-31; Fixed: see table
  19    Osc Frequency Fine             0-99      Ratio: 1.00-1.99; Fixed: see table
  20    Osc Detune                     0-14      Center=7, use detune formula
```

---

## Packed Voice Memory (VMEM) - 128 bytes per voice

32 voices packed into 4096 bytes:

```
Offset  Bits    Description
------  ----    -----------
  0-16   all    Operator 6 (packed, 17 bytes)
 17-33   all    Operator 5 (packed, 17 bytes)
 34-50   all    Operator 4 (packed, 17 bytes)
 51-67   all    Operator 3 (packed, 17 bytes)
 68-84   all    Operator 2 (packed, 17 bytes)
 85-101  all    Operator 1 (packed, 17 bytes)
   102          Pitch EG R1
   103          Pitch EG R2
   104          Pitch EG R3
   105          Pitch EG R4
   106          Pitch EG L1
   107          Pitch EG L2
   108          Pitch EG L3
   109          Pitch EG L4
   110   4:0    Algorithm (0-31)
   111   2:0    Feedback (0-7)
         3      Osc Key Sync
   112          LFO Speed
   113          LFO Delay
   114          LFO PMD
   115          LFO AMD
   116   0      LFO Sync
         3:1    LFO Wave
         6:4    Pitch Mod Sens
   117          Transpose
118-127  all    Voice Name (10 ASCII chars)
```

### Packed Operator Data (17 bytes each)

**Verified from Dexed PluginData.cpp:**

```
Offset  Bits    Description                     Packing Formula
------  ----    -----------                     ---------------
   0            EG Rate 1                       direct
   1            EG Rate 2                       direct
   2            EG Rate 3                       direct
   3            EG Rate 4                       direct
   4            EG Level 1                      direct
   5            EG Level 2                      direct
   6            EG Level 3                      direct
   7            EG Level 4                      direct
   8            Level Scale Break Point         direct
   9            Left Depth                      direct
  10            Right Depth                     direct
  11    1:0     Left Curve                      (leftCurve & 3) | ((rightCurve & 3) << 2)
        3:2     Right Curve
  12    2:0     Rate Scaling                    (rateScaling & 7) | ((detune & 0x0F) << 3)
        6:3     Detune (0-14, center=7)
  13    1:0     Amp Mod Sens                    (ampModSens & 3) | ((keyVelSens & 7) << 2)
        4:2     Key Velocity Sens
  14            Output Level                    direct
  15    0       Osc Mode                        (oscMode & 1) | ((freqCoarse & 0x1F) << 1)
        5:1     Frequency Coarse (0-31)
  16            Frequency Fine                  direct
```

**C++ Pack/Unpack (from Dexed):**
```cpp
// Packing operator data (voice to packed)
packed[11] = (op.leftCurve & 3) | ((op.rightCurve & 3) << 2);
packed[12] = (op.rateScaling & 7) | ((op.detune & 0x0F) << 3);
packed[13] = (op.ampModSens & 3) | ((op.keyVelSens & 7) << 2);
packed[15] = (op.oscMode & 1) | ((op.freqCoarse & 0x1F) << 1);

// Unpacking operator data (packed to voice)
op.leftCurve = packed[11] & 3;
op.rightCurve = (packed[11] >> 2) & 3;
op.rateScaling = packed[12] & 7;
op.detune = (packed[12] >> 3) & 0x0F;  // Returns 0-14
op.ampModSens = packed[13] & 3;
op.keyVelSens = (packed[13] >> 2) & 7;
op.oscMode = packed[15] & 1;
op.freqCoarse = (packed[15] >> 1) & 0x1F;
```

---

## ACED (DX7II Additional Voice Data) - 35 bytes

DX7II-specific voice extensions, sent as a separate SysEx message.

**SysEx Format:**
```
F0 43 0n 06 00 23 [35 bytes data] [checksum] F7
```

**Data Structure:**

```
Offset  Description                    Range      Engine Treatment
------  -----------                    -----      ----------------
   0    OP6 AM Enable                  0-1        Per-operator AM on/off
   1    OP5 AM Enable                  0-1
   2    OP4 AM Enable                  0-1
   3    OP3 AM Enable                  0-1
   4    OP2 AM Enable                  0-1
   5    OP1 AM Enable                  0-1
   6    Pitch EG Range                 0-3        0=±6 semitones, 1=±1 oct,
                                                  2=±2 oct, 3=±8 oct
   7    LFO Key Trigger                0-1        0=free-run, 1=reset on note
   8    Pitch EG Velocity Sens         0-7        Higher = more PEG from velocity
   9    Unison Detune Depth            0-7        ~5 cents per step
  10    Reserved                       0          Must be 0
11-20   Voice Name Extension           10 chars   Additional 10 chars (total 20)
  21    Pitch Bend Mode                0-3        0=Normal, 1=Low only,
                                                  2=High only, 3=KeyOn only
  22    Pitch Bend Step                0-12       0=smooth, 1-12=semitone steps
  23    Pitch Bend Range               0-12       Max bend in semitones
  24    Random Pitch Depth             0-7        Random detune amount
  25    Portamento Mode                0-1        0=Fingered (legato), 1=Fulltime
  26    Portamento Glissando           0-1        0=smooth, 1=stepped (semitones)
  27    Portamento Time                0-99       Glide time (higher=slower)
  28    Mod Wheel Pitch                0-99       MW → pitch mod depth
  29    Mod Wheel Amp                  0-99       MW → amplitude mod depth
  30    Mod Wheel EG Bias              0-99       MW → EG bias depth
  31    Foot Ctrl Pitch                0-99       FC → pitch mod depth
  32    Foot Ctrl Amp                  0-99       FC → amplitude mod depth
  33    Foot Ctrl EG Bias              0-99       FC → EG bias depth
  34    Key Mode                       0-3        0=Poly, 1=Mono,
                                                  2=Unison Poly, 3=Unison Mono
```

**Note:** The ACED data extends the base DX7 voice with DX7II-specific features.
When loading a DX7 voice (VCED only), ACED should be set to default values.

---

## Performance Data (PCED) - 51 bytes

The DX7II Performance mode stores settings for playing two voices simultaneously.

**SysEx Format:**
```
F0 43 0n 7E 00 33 [51 bytes data] [checksum] F7
```

**Data Structure:**

```
Offset  Description                    Range      Engine Treatment
------  -----------                    -----      ----------------
   0    Voice Mode                     0-2        0=Single, 1=Dual, 2=Split
   1    Voice A Number                 0-63       Internal voice number
   2    Voice A Source                 0-1        0=Internal, 1=Cartridge
   3    Voice B Number                 0-63       For Dual/Split modes
   4    Voice B Source                 0-1        0=Internal, 1=Cartridge
   5    Total Volume                   0-99       Master output level
   6    Balance                        0-99       50=center, <50=more A, >50=more B
   7    Dual Detune                    0-7        Voice B detune (~5 cents/step)
   8    Split Point                    0-127      MIDI note for split (60=C4)
   9    Note Shift A                   0-48       24=no shift, ±24 semitones
  10    Note Shift B                   0-48       24=no shift, ±24 semitones
  11    EG Forced Damp                 0-1        Force EG to L4 on note-off
  12    Micro Tuning A Enable          0-1        Enable microtuning for Voice A
  13    Micro Tuning B Enable          0-1        Enable microtuning for Voice B
  14    Micro Tuning Table             0-74       See microtuning table section
  15    Micro Tuning Key               0-11       Root key (0=C, 11=B)
  16    Pan Mode                       0-3        0=off, 1=fixed, 2=EG, 3=LFO
  17    Pan Select                     0-2        0=LFO, 1=Velocity, 2=Key
  18    Pan Range                      0-99       Pan sweep amount
  19    Pan EG Rate 1                  0-99       Pan envelope rate 1
  20    Pan EG Rate 2                  0-99
  21    Pan EG Rate 3                  0-99
  22    Pan EG Rate 4                  0-99
  23    Pan EG Level 1                 0-99       0=full left, 99=full right
  24    Pan EG Level 2                 0-99
  25    Pan EG Level 3                 0-99
  26    Pan EG Level 4                 0-99
  27    FS1 Voice Assign               0-2        0=A, 1=B, 2=Both
  28    FS2 Mode                       0-3        0=Sustain, 1=Porta, 2=Hold, 3=Soft
  29    FS2 Voice Assign               0-2        0=A, 1=B, 2=Both
  30    FS2 Range                      0-99       Effect amount (for mode)
  31    CS1 Voice Assign               0-2        0=A, 1=B, 2=Both
  32    CS1 Parameter                  0-104      See controller param table
  33    CS2 Voice Assign               0-2        0=A, 1=B, 2=Both
  34    CS2 Parameter                  0-104      See controller param table
35-54   Performance Name               20 chars   ASCII, space-padded
```

**Controller Parameter Values (CS1/CS2 Parameter, offset 32/34):**

| Value | Parameter |
|-------|-----------|
| 0-5 | OP1-OP6 Level |
| 6-11 | OP1-OP6 EG Rate |
| 12-17 | OP1-OP6 EG Bias |
| 18 | Pitch EG Rate |
| 19 | Pitch EG Bias |
| 20 | LFO PMD |
| 21 | LFO AMD |
| 22 | Pitch Bend |
| 23-104 | Reserved/extended |

---

## System Setup Data - 20 bytes

System-wide configuration stored with Voice/Performance data.

```
Offset  Description                    Range      Engine Treatment
------  -----------                    -----      ----------------
   0    Master Tune                    0-127      64=A4=440Hz, ±~1.6 cent/step
   1    Cartridge Bank                 0-3        Active cartridge bank (A-D)
   2    MIDI Transmit Channel          0-16       0=off, 1-16=channel
   3    MIDI Receive Channel A         0-16       0=off, 1-16=channel
   4    MIDI Receive Channel B         0-16       For Voice B in Perf mode
   5    Omni Mode                      0-1        0=off, 1=on (receive all ch)
   6    Local Control                  0-1        0=off, 1=on
   7    Note On/Off Mode               0-2        0=Normal, 1=Odd, 2=Even
   8    Program Change Mode            0-2        0=Off, 1=Normal, 2=Programmable
   9    CS1 MIDI Control Number        5-31       CC number for CS1
  10    CS2 MIDI Control Number        5-31       CC number for CS2
  11    FC1 MIDI Control Number        0-95       CC number for FC1
  12    FC2 MIDI Control Number        0-95       CC number for FC2
  13    Aftertouch Control Number      0-95       CC for aftertouch routing
  14    BC Control Number              0-95       CC for breath controller
```

---

## Micro Tuning Data - 264 bytes total (12 scales × 22 bytes each)

Each microtuning scale consists of 12 pitch offsets plus a name:

```
Offset  Description                    Range
------  -----------                    -----
  0     C tuning offset                -64 to +63 cents (signed byte)
  1     C# tuning offset               -64 to +63
  2     D tuning offset                -64 to +63
  3     D# tuning offset               -64 to +63
  4     E tuning offset                -64 to +63
  5     F tuning offset                -64 to +63
  6     F# tuning offset               -64 to +63
  7     G tuning offset                -64 to +63
  8     G# tuning offset               -64 to +63
  9     A tuning offset                -64 to +63
 10     A# tuning offset               -64 to +63
 11     B tuning offset                -64 to +63
```

---

## Fractional Scaling Data - 44 bytes per voice

```
Offset  Description                    Range
------  -----------                    -----
  0     Notes 21-23 (A0-B0) Level      0-255
  1     Notes 24-26 (C1-D1) Level      0-255
  2     Notes 27-29 (D#1-F1) Level     0-255
  ...   (continues for keyboard range)
 43     Notes 126-127 Level            0-255
```

Total: 43 three-note groups covering MIDI notes 21-127

---

## SysEx Message Wrappers

### Single Voice Dump

```
F0        SysEx start
43        Yamaha ID
0n        n = device number (0-15)
00        Format: single voice
01 1B     Byte count: 155 (0x9B) as 7-bit: 01 1B
[155]     Voice data (VCED format)
[1]       Checksum
F7        SysEx end
```

### 32 Voice Bulk Dump

```
F0        SysEx start
43        Yamaha ID
0n        n = device number (0-15)
09        Format: 32 packed voices
20 00     Byte count: 4096 (0x1000) as 7-bit: 20 00
[4096]    32 packed voices (VMEM format)
[1]       Checksum
F7        SysEx end
```

### ACED Dump (DX7II)

```
F0        SysEx start
43        Yamaha ID
0n        n = device number (0-15)
06        Format: ACED
00 23     Byte count: 35 (0x23)
[35]      ACED data
[1]       Checksum
F7        SysEx end
```

---

## Checksum Calculation

**Verified from Dexed source (PluginData.cpp):**

```cpp
// Exact implementation from Dexed
int sysexChecksum(const uint8_t *sysex, int size) {
    int sum = 0;
    for (int i = 0; i < size; sum -= sysex[i++]);
    return sum & 0x7F;
}
```

Equivalent Python:
```python
def calc_checksum(data: bytes) -> int:
    """
    Yamaha SysEx checksum (verified from Dexed):
    Negative sum masked to 7 bits
    """
    return (-sum(data)) & 0x7F
```

**Note:** This is equivalent to two's complement but the Dexed implementation
uses direct negative accumulation for clarity.

---

## Byte Count Encoding

For byte counts > 127, split into two 7-bit bytes:

```python
def encode_byte_count(count: int) -> tuple:
    """Encode byte count as two 7-bit values"""
    msb = (count >> 7) & 0x7F
    lsb = count & 0x7F
    return (msb, lsb)

# Examples:
# 155 (0x9B) -> (0x01, 0x1B)
# 4096 (0x1000) -> (0x20, 0x00)
```

---

## Engine Lookup Tables Reference

All tables verified from Dexed source code. See [06-FM-Engine.md](06-FM-Engine.md) 
for complete implementations.

### LFO Speed (0-99 → Hz)

```python
LFO_SPEED_HZ = [
    0.063, 0.125, 0.312, 0.437, 0.625, 0.812, 0.999, 1.499, 1.561, 1.687,
    1.874, 2.061, 2.311, 2.437, 2.624, 2.811, 2.999, 3.311, 3.436, 3.623,
    3.811, 3.998, 4.373, 4.498, 4.685, 4.873, 5.060, 5.685, 5.810, 5.998,
    6.185, 6.373, 6.935, 7.123, 7.310, 7.498, 7.685, 8.497, 8.623, 8.810,
    8.998, 9.185, 9.997, 10.185, 10.372, 10.560, 10.748, 11.560, 11.685, 11.872,
    12.060, 12.247, 12.997, 13.122, 13.310, 13.497, 13.685, 14.497, 14.622, 14.810,
    14.997, 15.185, 15.997, 16.122, 16.310, 16.498, 16.685, 17.497, 17.622, 17.810,
    17.998, 18.185, 18.998, 19.122, 19.310, 19.498, 19.685, 20.498, 20.622, 20.810,
    20.998, 21.185, 21.998, 22.123, 22.310, 22.498, 22.685, 23.498, 23.685, 23.873,
    24.060, 24.248, 24.998, 25.186, 25.373, 25.561, 25.748, 26.561, 26.748, 26.936
]
```

### Velocity Curve (MIDI 0-127 → Internal 0-254)

MIDI velocity is converted to index (velocity >> 1), then lookup:

```python
VELOCITY_TABLE = [
    0, 70, 86, 97, 106, 114, 121, 126, 132, 138, 142, 148, 152, 158,
    160, 166, 170, 176, 178, 184, 186, 192, 196, 200, 204, 208, 212,
    216, 218, 222, 226, 228, 232, 234, 238, 240, 242, 246, 246, 250,
    250, 250, 250, 254, 254, 254, 254, 254, 254, 254, 254, 254, 254,
    254, 254, 254, 254, 254, 254, 254, 254, 254, 254, 254
]
```

### Pitch Mod Sensitivity (0-7)

```python
PITCH_MOD_SENS = [0, 10, 20, 33, 55, 92, 153, 255]  # Internal scale
```

### Amp Mod Sensitivity (0-3)

```python
AMP_MOD_SENS = [0.0, 0.259, 0.428, 1.0]  # Normalized depth
```

### Detune Formula

```python
import math

def detune_multiplier(midi_note: int, detune: int) -> float:
    """
    detune: 0-14 (center = 7)
    Returns frequency multiplier
    """
    freq_hz = 440.0 * (2 ** ((midi_note - 69) / 12))
    logfreq = math.log2(freq_hz)
    logfreq_q24 = int(logfreq * (1 << 24))
    
    detune_ratio = 0.0209 * math.exp(-0.396 * (logfreq_q24 / (1 << 24))) / 7
    return 1.0 + detune_ratio * (detune - 7)
```

### Coarse Frequency Ratios (Ratio Mode)

```python
RATIO_COARSE = [0.5] + list(range(1, 32))  # 0=0.5, 1-31=1-31
```

### Fine Frequency Formula (Ratio Mode)

```python
fine_ratio = 1.0 + (fine_value / 100)  # 0-99 → 1.00-1.99
```
