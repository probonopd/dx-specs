# DX7/DX7II Binary Formats

> **Source:** [YamahaSynthFileFormats](https://github.com/DerekCook/YamahaSynthFileFormats) (010 Editor Binary Templates)
> **Verified:** Cross-checked with Dexed source code where applicable

## Format Overview

| Format | Size | Format ID | DX7 | DX7II | Description |
|--------|------|-----------|-----|-------|-------------|
| [VCED](VCED.md) | 155 bytes | 0x00 | ✅ | ✅ | Unpacked voice edit buffer |
| [VMEM](VMEM.md) | 128 bytes | 0x09 | ✅ | ✅ | Packed voice (32 in bank) |
| [ACED](ACED.md) | 73 bytes | 0x05 | ❌ | ✅ | DX7II voice extensions (unpacked) |
| [AMEM](AMEM.md) | 35 bytes | 0x06 | ❌ | ✅ | DX7II voice extensions (packed) |
| [PMEM](PMEM.md) | 51 bytes | 0x7E | ❌ | ✅ | DX7II performance |

---

## Format Relationships

```
┌─────────────────────────────────────────────────────────┐
│                     DX7 Voice                           │
│                                                         │
│  ┌─────────┐    pack     ┌─────────┐                   │
│  │  VCED   │ ──────────► │  VMEM   │                   │
│  │155 bytes│ ◄────────── │128 bytes│                   │
│  └─────────┘   unpack    └─────────┘                   │
│                                                         │
│            × 32 voices = 4096 bytes                    │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                 DX7II Extensions                        │
│                                                         │
│  ┌─────────┐    pack     ┌─────────┐                   │
│  │  ACED   │ ──────────► │  AMEM   │                   │
│  │ 73 bytes│ ◄────────── │ 35 bytes│                   │
│  └─────────┘   unpack    └─────────┘                   │
│                                                         │
│            × 32 voices = 1120 bytes                    │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                 DX7II Performance                       │
│                                                         │
│  ┌─────────┐                                           │
│  │  PMEM   │   × 32 performances = 1632 bytes          │
│  │ 51 bytes│                                           │
│  └─────────┘                                           │
└─────────────────────────────────────────────────────────┘
```

---

## Complete DX7II Voice

A complete DX7II voice consists of:

| Component | Size | Contains |
|-----------|------|----------|
| VCED or VMEM | 155/128 | Base DX7 voice parameters |
| ACED or AMEM | 73/35 | DX7II-specific extensions |

**Note:** When sending a single voice to DX7II, send VCED followed by ACED. When sending a bank, send VMEM followed by AMEM.

---

## SysEx Message Structure

See [SysEx-Common.md](SysEx-Common.md) for:
- Yamaha SysEx header format
- Checksum calculation algorithm
- Byte count encoding
- Parameter change messages
- Dump request messages

---

## DX7II-Only Features (not in Dexed)

These parameters are stored in ACED/AMEM and PMEM:

### Voice Extensions (ACED/AMEM)
- Per-operator Amplitude Modulation enable
- Pitch EG Range (4 options: 6 semitones to 8 octaves)
- Pitch EG Velocity sensitivity
- LFO Multi mode (independent phase per voice)
- Unison mode with detune
- Extended Pitch Bend modes (Low, High, Key On)
- Random Pitch fluctuation
- FC2 controller routing
- Fractional Scaling mode

### Performance Mode (PMEM)
- Dual voice layering
- Split keyboard with adjustable split point
- Per-voice note shift (±24 semitones)
- Voice balance control
- Dual detune
- Pan envelope generator (4-stage)
- Pan LFO/Velocity/Key control
- Microtuning selection per voice
- Continuous Slider assignments
- Footswitch mode assignments

---

## File Format Notes

### .syx Files
Standard SysEx files include the complete message with F0/F7 markers:
```
F0 43 00 09 20 00 [4096 bytes] [checksum] F7
```

### Raw Voice Data
Some utilities store raw voice data without SysEx wrapper. Check for F0 header to determine format.

### Bank Files
DX7 banks typically contain:
- 4104 bytes: VMEM with SysEx wrapper
- 5232 bytes: VMEM + AMEM with SysEx wrappers (DX7II)

---

## Implementation Order

For a DX7II-compatible VST3:

1. **VCED/VMEM** - Core DX7 voice import/export
2. **SysEx parsing** - Header, checksum validation
3. **ACED/AMEM** - DX7II voice extensions
4. **PMEM** - Performance mode support

---

## Source Files

The original 010 Editor binary templates are in `/workspaces/codespaces-blank/yamaha-formats/`:
- `DX7 Definitions.bt`
- `DX7 VCED Sysex Message.bt`
- `DX7 VMEM Sysex Message.bt`
- `DX7II ACED Sysex Message.bt`
- `DX7II AMEM Sysex Message.bt`
- `DX7II PMEM Sysex Message.bt`
