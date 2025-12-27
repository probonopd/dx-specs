# Sources and References

This documentation was compiled from the following sources:

## Primary Sources

### Official Yamaha Documentation
- **Yamaha DX7II FD/D Owner's Manual** - Original parameter descriptions and specifications
- **DX7II MIDI Implementation Chart** (November 21, 1986) - Official MIDI specification

### Open Source Implementations

| Project | License | URL | Used For |
|---------|---------|-----|----------|
| **Dexed** | Apache 2.0 | [github.com/asb2m10/dexed](https://github.com/asb2m10/dexed) | FM engine verification, LFO tables, velocity curves |
| **YamahaSynthFileFormats** | - | [github.com/DerekCook/YamahaSynthFileFormats](https://github.com/DerekCook/YamahaSynthFileFormats) | Binary template definitions (010 Editor .bt files) |
| **Edisyn** | Apache 2.0 | [github.com/eclab/edisyn](https://github.com/eclab/edisyn) | Parameter ranges, SysEx format verification |

---

## Verified Engine Values (from Dexed)

The following critical values were extracted and verified from Dexed source code:

### LFO Speed Table
- **Source:** `dexed/Source/msfa/lfo.cc`
- 100-entry lookup table mapping LFO Speed (0-99) to frequency

### Velocity Curve
- **Source:** `dexed/Source/msfa/dx7note.cc`
- 64-entry non-linear velocity response table

### Pitch Modulation Sensitivity (PMS)
- **Source:** `dexed/Source/msfa/dx7note.cc`
- 8-value lookup: `[0, 10, 20, 33, 55, 92, 153, 255]`

### Amplitude Modulation Sensitivity (AMS)
- **Source:** `dexed/Source/msfa/dx7note.cc`
- 4-value lookup: `[0, 0.26, 0.43, 1.0]` (normalized)

### Detune Formula
- **Source:** `dexed/Source/msfa/exp2.cc`
- Frequency-dependent formula verified

---

## Binary Format Sources (YamahaSynthFileFormats)

The following 010 Editor binary templates were used for exact byte-level specifications:

| File | Format | Description |
|------|--------|-------------|
| `DX7 Definitions.bt` | - | Format IDs, constants |
| `DX7 VCED Sysex Message.bt` | VCED | 155-byte unpacked voice |
| `DX7 VMEM Sysex Message.bt` | VMEM | 128-byte packed voice |
| `DX7II ACED Sysex Message.bt` | ACED | 73-byte DX7II extensions |
| `DX7II AMEM Sysex Message.bt` | AMEM | 35-byte packed ACED |
| `DX7II PMEM Sysex Message.bt` | PMEM | 51-byte performance |

**Repository:** https://github.com/DerekCook/YamahaSynthFileFormats/tree/master/DX7

---

## DX7II-Specific Information

Parameters not covered by Dexed (DX7-only emulator) were documented from:

1. **YamahaSynthFileFormats** - ACED, AMEM, PMEM binary structures
2. **Yamaha DX7II Service Manual** - Hardware specifications
3. **Community SysEx documentation** - Parameter ranges and behaviors

### DX7II-Only Features Documented
- ACED/AMEM voice extensions (Unison, Multi-LFO, Pitch EG Range, etc.)
- PMEM performance mode (Dual/Split, Pan EG, Microtuning)
- Extended controller assignments
- Fractional Scaling mode

---

## Algorithm Diagrams

Algorithm routing diagrams based on:
- Yamaha DX7 Operator's Manual
- Dexed algorithm implementation
- Community-verified corrections

---

## License Considerations

This documentation is provided for educational and implementation purposes.

- **Dexed** code references: Apache License 2.0
- **Edisyn** code references: Apache License 2.0
- **YamahaSynthFileFormats**: Binary templates (public reference)
- Original Yamaha specifications: Referenced for accuracy

---

## Contributing

If you find errors or have additional verified information:
1. Cross-check against hardware or authoritative sources
2. Note the source of your correction
3. Submit a pull request with documentation

---

## Acknowledgments

- **Pascal Gauthier** (asb2m10) - Dexed FM synthesis engine
- **Derek Cook** - YamahaSynthFileFormats binary templates
- **Sean Luke** (eclab) - Edisyn patch editor
- **Yamaha Corporation** - Original DX7/DX7II synthesizers
