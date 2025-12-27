# DX7II MIDI Implementation

## Basic MIDI Specification

| Property | Value |
|----------|-------|
| MIDI Version | 1.0 |
| Date | 11/21/1986 |

---

## Channel Configuration

### Default Settings
- **Transmit Channel**: 1–16 (memorized in System Setup)
- **Receive Channels**: 1–16 (Voice A and Voice B can have separate channels)

### MIDI Modes Supported
| Mode | Receive | Transmit |
|------|---------|----------|
| Mode 1 (Omni On, Poly) | ✓ | ✗ |
| Mode 2 (Omni On, Mono) | ✓ | ✗ |
| Mode 3 (Omni Off, Poly) | ✓ | ✓ |
| Mode 4 (Omni Off, Mono M=1) | ✓ | ✗ |

---

## Note Messages

### Note Range
| Property | Transmit | Receive |
|----------|----------|---------|
| Note Range | 36–96 | 0–127 |
| True Voice | — | 1–127 |

### Velocity
| Type | Transmit | Receive |
|------|----------|---------|
| Note On | ✓ (v=1–127, format 9nH) | ✓ (v=1–127) |
| Note Off | ✗ (uses 9nH v=0) | ✗ |

---

## Aftertouch

| Type | Transmit | Receive |
|------|----------|---------|
| Channel (Mono) | ✓ | ✓ |
| Key (Poly) | ✗ | ✗ |

---

## Pitch Bend

- **Resolution**: 7-bit
- **Receive Range**: 0–12 semitones (configurable)
- **Transmit/Receive**: ✓/✓

---

## Control Change Messages

### Standard Controllers

| CC# | Name | Transmit | Receive |
|-----|------|----------|---------|
| 1 | Modulation Wheel | ✓ | ✓ |
| 2 | Breath Controller | ✓ | ✓ |
| 4 | Foot Controller | ✓ | ✓ |
| 5 | Portamento Time | ✗ | ✓ |
| 6 | Data Entry (MSB) | ✓ | ✗ |
| 7 | Volume | ✓ | ✓ |
| 8 | Balance | ✗ | ✓ |
| 10 | Pan | ✗ | ✓ |
| 64 | Sustain Pedal | ✓ | ✓ |
| 65 | Portamento Switch | ✓ | ✓ |
| 66 | Sostenuto | ✓ | ✓ |
| 67 | Soft Pedal | ✓ | ✓ |
| 96 | Data Increment | ✓ | ✓ |
| 97 | Data Decrement | ✓ | ✓ |

### Continuous Sliders (Configurable)
- **CC Range**: 5–31 (configurable for CS1/CS2)
- **Receive Range**: 11–31

---

## Program Change

| Property | Transmit | Receive |
|----------|----------|---------|
| Enabled | ✓ (0–127) | ✓ (0–127) |
| True Range | — | 0–127 |

### Program Number Mapping
| Program Change | Memory Location |
|----------------|-----------------|
| 0–63 | Internal Memory |
| 64–127 | Cartridge Memory |

### Program Change Transmission Modes
| Mode | Behavior |
|------|----------|
| Off | No program changes transmitted |
| Normal | Same program number transmitted |
| Programmable | Custom mapping per program |

### Immediate Program Change
- Hold current Play Mode button
- Type 3-digit program number (001–128)
- Transmits immediately

---

## System Exclusive

### Device Number
- **Range**: 1–16 or OFF
- Used for Yamaha-specific SysEx communication

### Receive Block
- Can receive into Internal Voices 1–32 OR 33–64 (configurable)

### SysEx Transmission
Transmits when Device Number is not OFF:
- Voice parameters
- Performance parameters
- Bulk data dumps

---

## System Messages

| Message | Transmit | Receive |
|---------|----------|---------|
| Song Position | ✗ | ✗ |
| Song Select | ✗ | ✗ |
| Tune Request | ✗ | ✗ |
| Clock | ✗ | ✗ |
| Start/Stop/Continue | ✗ | ✗ |
| Active Sensing | ✓ | ✓ |
| System Reset | ✗ | ✗ |

---

## Auxiliary Messages

| Message | Transmit | Receive |
|---------|----------|---------|
| Local On/Off | ✗ | ✗ |
| All Notes Off | ✗ | ✓ (CC 126, 127) |

---

## System Setup Parameters (Stored in Memory)

| Parameter | Button | Description |
|-----------|--------|-------------|
| Master Tuning | 14 | Global tuning offset |
| Cartridge Bank | 15 | Active cartridge bank |
| MIDI Transmit Channel | 31 | Outgoing channel |
| MIDI Receive Channel A | 31 | Voice A receive channel |
| MIDI Receive Channel B | 31 | Voice B receive channel |
| Omni Mode | 31 | ON/OFF |
| Local | 31 | ON/OFF |
| Control Numbers | 31 | CC assignments |
| Note On/Off | 31 | Off, Odd, Even |
| PC Trans Mode | 31 | Off, Normal, Programmable |
| Program Change Out | 31 | Custom PC mappings |

---

## Note On/Off Parameter

| Setting | Behavior |
|---------|----------|
| Off | All keys produce notes normally |
| Odd | Only odd-numbered notes sound |
| Even | Only even-numbered notes sound |

**Use case**: Creating interesting MIDI effects with connected instruments

---

## Local On/Off

| Setting | Behavior |
|---------|----------|
| Local On | Keyboard plays internal synth |
| Local Off | Keyboard only sends MIDI, internal synth controlled via MIDI In |

**Use case**: Avoiding MIDI loops when using external sequencer
