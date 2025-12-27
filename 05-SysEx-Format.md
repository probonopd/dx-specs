# DX7II System Exclusive (SysEx) Specifications

## SysEx Message Format

All Yamaha DX7II SysEx messages follow this structure:

```
F0 43 <sub-status> <format> <data...> <checksum> F7
```

| Byte | Description |
|------|-------------|
| F0 | SysEx Start |
| 43 | Yamaha Manufacturer ID |
| 0s | Sub-status (s = device number 0-15, or 2s for parameter change) |
| format | Data format identifier |
| data | Payload data |
| checksum | 2's complement of data sum, masked to 7 bits |
| F7 | SysEx End |

---

## Device Number

- **Range**: 0–15 (corresponds to MIDI channels 1–16)
- **Setting**: Via MIDI Device Number parameter

---

## Format Numbers (Byte after Sub-Status)

| Format | Description | Data Size |
|--------|-------------|-----------|
| 00 | Voice Bulk Data (32 voices, packed) | 4096 bytes |
| 01 | Voice Bulk Data (32 voices, ACED+VCED) | — |
| 05 | 1 Voice (VCED - Voice Edit Buffer) | 155 bytes |
| 06 | 1 Voice (ACED - Additional Voice, DX7II) | 35 bytes |
| 09 | 32 Packed Voices (VMEM format) | 4096 bytes |
| 0E | Performance Bulk (PCED) | — |
| 7E | System Setup | — |

---

## Voice Formats

### VCED Format (Voice Edit Buffer) - 155 bytes

Single voice, unpacked format for editing:

| Offset | Size | Parameter |
|--------|------|-----------|
| 0–20 | 21 | Operator 6 data |
| 21–41 | 21 | Operator 5 data |
| 42–62 | 21 | Operator 4 data |
| 63–83 | 21 | Operator 3 data |
| 84–104 | 21 | Operator 2 data |
| 105–125 | 21 | Operator 1 data |
| 126 | 1 | Pitch EG Rate 1 |
| 127 | 1 | Pitch EG Rate 2 |
| 128 | 1 | Pitch EG Rate 3 |
| 129 | 1 | Pitch EG Rate 4 |
| 130 | 1 | Pitch EG Level 1 |
| 131 | 1 | Pitch EG Level 2 |
| 132 | 1 | Pitch EG Level 3 |
| 133 | 1 | Pitch EG Level 4 |
| 134 | 1 | Algorithm (0–31) |
| 135 | 1 | Feedback (0–7) |
| 136 | 1 | Oscillator Sync (0–1) |
| 137 | 1 | LFO Speed |
| 138 | 1 | LFO Delay |
| 139 | 1 | LFO Pitch Mod Depth |
| 140 | 1 | LFO Amp Mod Depth |
| 141 | 1 | LFO Sync (0–1) |
| 142 | 1 | LFO Wave (0–5) |
| 143 | 1 | Pitch Mod Sensitivity |
| 144 | 1 | Transpose (0–48, center=24) |
| 145–154 | 10 | Voice Name (ASCII) |

#### Operator Data (21 bytes per operator)

| Offset | Parameter | Range |
|--------|-----------|-------|
| 0 | EG Rate 1 | 0–99 |
| 1 | EG Rate 2 | 0–99 |
| 2 | EG Rate 3 | 0–99 |
| 3 | EG Rate 4 | 0–99 |
| 4 | EG Level 1 | 0–99 |
| 5 | EG Level 2 | 0–99 |
| 6 | EG Level 3 | 0–99 |
| 7 | EG Level 4 | 0–99 |
| 8 | Level Scale Break Point | 0–99 (C3=39) |
| 9 | Level Scale Left Depth | 0–99 |
| 10 | Level Scale Right Depth | 0–99 |
| 11 | Level Scale Left Curve | 0–3 |
| 12 | Level Scale Right Curve | 0–3 |
| 13 | Rate Scaling | 0–7 |
| 14 | Amp Mod Sensitivity | 0–3 |
| 15 | Key Velocity Sensitivity | 0–7 |
| 16 | Output Level | 0–99 |
| 17 | Osc Mode (0=Ratio, 1=Fixed) | 0–1 |
| 18 | Osc Frequency Coarse | 0–31 |
| 19 | Osc Frequency Fine | 0–99 |
| 20 | Osc Detune | 0–14 (center=7) |

---

### VMEM Format (32 Packed Voices) - 4096 bytes

Packed format for 32 voices (128 bytes per voice):

| Offset | Size | Description |
|--------|------|-------------|
| 0–127 | 128 | Voice 1 |
| 128–255 | 128 | Voice 2 |
| ... | ... | ... |
| 3968–4095 | 128 | Voice 32 |

#### Packed Voice Format (128 bytes)

Bytes are packed to save space. Key differences from VCED:
- Operator data is 17 bytes (vs 21)
- Some parameters share bytes

| Offset | Bits | Parameter |
|--------|------|-----------|
| 0–5 | all | OP6 EG Rates 1-4, Levels 1-4, etc. |
| ... | ... | ... |
| 102–110 | all | Pitch EG data |
| 111 | 4:0 | Algorithm |
| 112 | 5:3 | Feedback, 0 | LFO Sync |
| 113–117 | all | LFO parameters |
| 118–127 | all | Voice Name |

---

## ACED Format (DX7II Additional Voice Data) - 35 bytes

Additional parameters specific to DX7II:

| Offset | Parameter | Range |
|--------|-----------|-------|
| 0 | OP1 AMS Enable | 0–1 |
| 1 | OP2 AMS Enable | 0–1 |
| 2 | OP3 AMS Enable | 0–1 |
| 3 | OP4 AMS Enable | 0–1 |
| 4 | OP5 AMS Enable | 0–1 |
| 5 | OP6 AMS Enable | 0–1 |
| 6 | Pitch EG Range | 0–3 (=1/2, 1, 2, 8 octaves) |
| 7 | LFO Key Trigger | 0–1 |
| 8 | Pitch EG by Velocity | 0–7 |
| 9 | Unison Detune | 0–7 |
| 10 | Reserved | — |
| 11–20 | Voice Name Extension | 10 chars |
| 21 | Pitch Bend Mode | 0–3 |
| 22 | Pitch Bend Step | 0–12 |
| 23 | Pitch Bend Range | 0–12 |
| 24 | Random Pitch Depth | 0–7 |
| 25 | Portamento Mode | 0–1 |
| 26 | Portamento Glissando | 0–1 |
| 27 | Portamento Time | 0–99 |
| 28 | Mod Wheel Pitch | 0–99 |
| 29 | Mod Wheel Amplitude | 0–99 |
| 30 | Mod Wheel EG Bias | 0–99 |
| 31 | Foot Controller Pitch | 0–99 |
| 32 | Foot Controller Amplitude | 0–99 |
| 33 | Foot Controller EG Bias | 0–99 |
| 34 | Unison Mode | 0–3 |

---

## Performance SysEx (PCED) Format

### Single Performance - Estimated 94+ bytes

| Offset | Parameter | Range |
|--------|-----------|-------|
| 0 | Voice Mode | 0–2 (Single, Dual, Split) |
| 1 | Voice A Number (Internal) | 0–63 |
| 2 | Voice B Number (Internal) | 0–63 |
| 3 | Voice A Source | 0–1 (Int/Cart) |
| 4 | Voice B Source | 0–1 (Int/Cart) |
| 5 | Total Volume | 0–99 |
| 6 | Balance | 0–100 (center=50) |
| 7 | Dual Detune | 0–7 |
| 8 | Split Point | 0–127 (MIDI note) |
| 9 | Voice A Note Shift | 0–48 (center=24) |
| 10 | Voice B Note Shift | 0–48 (center=24) |
| 11 | EG Forced Damp | 0–1 |
| 12 | Micro Tuning Enable A | 0–1 |
| 13 | Micro Tuning Enable B | 0–1 |
| 14 | Micro Tuning Table Select | 0–74 |
| 15 | Micro Tuning Key (for key-based tunings) | 0–11 |
| 16 | Pan Mode | 0–3 |
| 17 | Pan Select | 0–2 (LFO, Velocity, Key) |
| 18 | Pan Range | 0–99 |
| 19–26 | Pan EG (4 rates, 4 levels) | 0–99 each |
| 27 | FS1 Voice Select | 0–2 (A, B, Both) |
| 28 | FS2 Mode | 0–3 (Sus, Port, Hold, Soft) |
| 29 | FS2 Voice Select | 0–2 |
| 30 | FS2 Range | 0–99 |
| 31 | CS1 Voice Select | 0–2 |
| 32 | CS1 Parameter | 0–104 |
| 33 | CS2 Voice Select | 0–2 |
| 34 | CS2 Parameter | 0–104 |
| 35–54 | Performance Name | 20 chars (ASCII) |

---

## Bulk Dump Request

To request data from DX7II:

```
F0 43 2n <format> F7
```

Where n = device number (0–15)

| Format | Data Requested |
|--------|----------------|
| 00 | 1 Voice (edit buffer) |
| 09 | 32 Voices (packed) |
| 0E | Performance data |

---

## Checksum Calculation

```python
def calculate_checksum(data: bytes) -> int:
    """Calculate Yamaha SysEx checksum"""
    total = sum(data) & 0x7F  # Mask to 7 bits
    checksum = (~total + 1) & 0x7F  # Two's complement, 7 bits
    return checksum
```

---

## Complete SysEx Examples

### Single Voice Dump (VCED)
```
F0 43 0n 00 01 1B <155 bytes of voice data> <checksum> F7
```

- `0n`: Device number (n=0-15)
- `00`: Voice format
- `01 1B`: Byte count (155 in hex)

### 32 Voice Bulk Dump (VMEM)
```
F0 43 0n 09 10 00 <4096 bytes of voice data> <checksum> F7
```

- `09`: 32-voice packed format
- `10 00`: Byte count (4096 in hex)

### ACED Dump (DX7II Additional)
```
F0 43 0n 06 00 23 <35 bytes of ACED data> <checksum> F7
```

- `06`: ACED format
- `00 23`: Byte count (35 in hex)

---

## Parameter Change (Real-Time)

For changing single parameters without full dump:

```
F0 43 1n <group> <param> <value> F7
```

- `1n`: Parameter change sub-status
- `group`: Parameter group
- `param`: Parameter number within group
- `value`: New value (7-bit)
