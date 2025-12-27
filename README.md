# DX7II VST3 Specification Documentation

> **Version:** 1.2 (Verified against Dexed + YamahaSynthFileFormats)**
> **Last Updated:** Restructured with per-format binary specifications

## Document Index

This documentation set provides complete specifications for implementing a VST3 plugin compatible with the Yamaha DX7II synthesizer.

---

## Core Documents

| # | Document | Description |
|---|----------|-------------|
| 01 | [DX7II-Overview](01-DX7II-Overview.md) | Instrument overview, features, architecture |
| 02 | [Performance-Parameters](02-Performance-Parameters.md) | Performance mode settings, pan, controllers |
| 03 | [Voice-Parameters](03-Voice-Parameters.md) | Voice structure, operators, envelopes |
| 04 | [MIDI-Implementation](04-MIDI-Implementation.md) | MIDI specification, CC mappings |
| 05 | [SysEx-Format](05-SysEx-Format.md) | System Exclusive overview (see formats/ for details) |
| 06 | [FM-Engine](06-FM-Engine.md) | **Verified** FM synthesis engine with exact formulas |
| 07 | [Algorithms](07-Algorithms.md) | All 32 algorithm diagrams and routing |
| 08 | [Controllers](08-Controllers.md) | Controller assignments, routing matrix |
| 09 | [MicroTuning](09-MicroTuning.md) | Tuning systems, custom tunings |
| 10 | [Memory-Organization](10-Memory-Organization.md) | Memory structure, storage types |
| 11 | [VST3-Implementation](11-VST3-Implementation.md) | Implementation guidance, code examples |
| 12 | [Binary-Formats](12-Binary-Formats.md) | Legacy - see formats/ directory |

---

## Binary Format Specifications

Detailed, byte-level format documentation verified against [YamahaSynthFileFormats](https://github.com/DerekCook/YamahaSynthFileFormats):

| Format | Document | Size | Description |
|--------|----------|------|-------------|
| VCED | [formats/VCED.md](formats/VCED.md) | 155 bytes | Unpacked voice edit buffer |
| VMEM | [formats/VMEM.md](formats/VMEM.md) | 128 bytes | Packed voice (32-bank = 4096) |
| ACED | [formats/ACED.md](formats/ACED.md) | 73 bytes | DX7II voice extensions |
| AMEM | [formats/AMEM.md](formats/AMEM.md) | 35 bytes | Packed ACED (32-bank = 1120) |
| PMEM | [formats/PMEM.md](formats/PMEM.md) | 51 bytes | DX7II performance |
| Common | [formats/SysEx-Common.md](formats/SysEx-Common.md) | - | Checksum, headers, parsing |

**Note:** ACED, AMEM, and PMEM are **DX7II-only** formats not supported by Dexed.

---

## Verification Status

Documents marked **Verified** have been cross-checked against:
- **Dexed** (Apache 2.0) - Open source DX7 emulator (asb2m10/dexed)
- **Edisyn** - Java-based patch editor (eclab/edisyn)
- Original Yamaha DX7/DX7II documentation

## Quick Reference

### Key Specifications

| Parameter | Value |
|-----------|-------|
| Polyphony | 16 voices |
| Operators | 6 per voice |
| Algorithms | 32 |
| LFOs | 16 (one per voice, DX7II) |
| Voice Memories | 64 |
| Performance Memories | 32 |
| MIDI Channels | 1-16 |
| Pitch Bend Range | 0-12 semitones |

### Data Sizes

| Data Type | Size | Format ID | Document |
|-----------|------|-----------|----------|
| Single Voice (VCED) | 155 bytes | 00 | [formats/VCED.md](formats/VCED.md) |
| Packed Voice (VMEM) | 128 bytes | - | [formats/VMEM.md](formats/VMEM.md) |
| 32 Voices (VMEM) | 4096 bytes | 09 | [formats/VMEM.md](formats/VMEM.md) |
| ACED (DX7II extra) | 73 bytes | 05 | [formats/ACED.md](formats/ACED.md) |
| AMEM (DX7II packed) | 35 bytes | 06 | [formats/AMEM.md](formats/AMEM.md) |
| Performance (PMEM) | 51 bytes | 7E | [formats/PMEM.md](formats/PMEM.md) |

### Yamaha SysEx Identifiers

| Byte | Meaning |
|------|---------|
| F0 | SysEx Start |
| 43 | Yamaha Manufacturer ID |
| 0n | Bulk dump (n=device number) |
| 1n | Parameter change |
| 2n | Dump request |
| F7 | SysEx End |

### Critical Engine Values (from Dexed)

| Parameter | Lookup/Formula |
|-----------|---------------|
| LFO Speed | 100-entry Hz table (0.06-27Hz) |
| Velocity | 64-entry non-linear table |
| Detune | Frequency-dependent formula |
| PMS | [0,10,20,33,55,92,153,255] |
| AMS | [0,0.26,0.43,1.0] normalized |

---

## DX7II vs DX7 Differences

The DX7II adds these features to the original DX7:

### Voice Enhancements
- Pitch EG Range selection (6 semitones to 8 octaves)
- Pitch EG Velocity sensitivity
- LFO Multi mode (independent per-voice LFOs)
- Key modes: Unison Poly, Unison Mono
- Pitch Bend modes: Low, High, Key On
- Random Pitch parameter
- ACED data block for extra parameters

### Performance Mode (New)
- Dual voice layering
- Split keyboard
- Adjustable split point
- Voice balance
- Dual detune
- Per-voice note shift
- EG Forced Damp
- Pan with LFO/Velocity/Key control
- Pan Envelope Generator
- Micro Tuning enable per voice

### Controllers (Enhanced)
- Footswitch 2 multi-modes
- Continuous Sliders 1 & 2 with 105 assignable parameters
- Foot Controller 1 can mirror CS1

### Micro Tuning (New)
- 11 preset tunings
- 2 user-definable tunings
- 63 cartridge tunings
- Key-dependent tuning selection

### Fractional Scaling (New)
- 3-note group level control
- 0-255 resolution
- Cartridge-based storage

---

## Implementation Priority

For a basic compatible VST3, implement in this order:

### Phase 1: Core FM Engine
1. 6-operator FM synthesis
2. All 32 algorithms
3. Operator envelope generators
4. Feedback
5. VCED SysEx import

### Phase 2: Voice Features
1. LFO with all waveforms
2. Pitch Envelope
3. Level Scaling
4. Rate Scaling
5. Velocity Sensitivity
6. VMEM bank import

### Phase 3: DX7II Extensions
1. ACED import
2. Key modes (Unison)
3. Pitch EG Range/Velocity
4. LFO Multi mode
5. Enhanced Pitch Bend modes

### Phase 4: Performance Mode
1. Dual/Split modes
2. Pan processing
3. Micro Tuning
4. Controller assignments
5. Performance SysEx

### Phase 5: Advanced
1. Fractional Scaling
2. Full MIDI implementation
3. Real-time SysEx parameter changes
4. Hardware compatibility testing

---

## Source Information

This documentation was extracted from:
- Yamaha DX7II FD/D Owner's Manual
- DX7II MIDI Implementation Chart (November 21, 1986)
- Community-documented SysEx specifications

For authentic sounds, obtain original DX7II voice banks in SysEx format and verify against hardware if possible.
