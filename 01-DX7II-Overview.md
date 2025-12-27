# DX7II Synthesizer Overview

## Instrument Identification

- **Model**: Yamaha DX7II FD/D
- **Type**: Digital Programmable Algorithm Synthesizer
- **Synthesis**: 6-Operator FM (Frequency Modulation)
- **Polyphony**: 16 voices

## Key Features vs Original DX7

| Feature | DX7 | DX7II |
|---------|-----|-------|
| Polyphony | 16 | 16 |
| Operators | 6 | 6 |
| Algorithms | 32 | 32 |
| LFOs | 1 (global) | 16 (one per voice) |
| Voice Memories | 32 | 64 |
| Performance Memories | N/A | 32 |
| Dual/Split Mode | No | Yes |
| Micro Tuning | No | Yes (11 presets + 2 user) |
| Fractional Scaling | No | Yes |
| Pitch EG Range | Fixed | Selectable (6 semitones - 8 octaves) |

## Architecture Overview

### Voice Structure
- 6 operators per voice
- 32 algorithms (same as DX7)
- Each operator has:
  - Oscillator (sine wave)
  - Envelope Generator (4-rate, 4-level)
  - Level Scaling
  - Velocity Sensitivity
  - Key Scaling

### Performance Mode
- Combines up to 2 voices
- Three sub-modes:
  - **Single**: One voice, full keyboard
  - **Dual**: Two voices layered across entire keyboard
  - **Split**: Voice A on left, Voice B on right (adjustable split point)

## Audio Outputs

- **Output A/Mix**: Left channel or mono mix
- **Output B**: Right channel
- **Headphones**: Stereo output

## Memory Organization

| Memory Type | Capacity |
|-------------|----------|
| Internal Voice | 64 voices |
| Internal Performance | 32 performances |
| System Setup | 1 |
| User Micro Tuning | 2 |
| RAM Cartridge Voice & Perf | 64 + 32 |
| RAM Cartridge Fractional Scaling | 64 |
| RAM Cartridge Micro Tuning | 63 |
