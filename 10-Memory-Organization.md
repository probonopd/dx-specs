# DX7II Memory Organization

## Memory Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                     INTERNAL MEMORY                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐    │
│  │           Voice & Performance Memory                 │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  • 64 Voice Memories                                │    │
│  │  • 32 Performance Memories                          │    │
│  │  • 1 System Setup Memory                            │    │
│  │  • 2 User Micro Tuning Memories                     │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Edit Buffer (Current)                   │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  • Current Voice being edited                       │    │
│  │  • Current Performance being edited                 │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Compare/Recall Buffer                   │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  • Previous version during editing                  │    │
│  │  • Used for Edit/Compare function                   │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    CARTRIDGE MEMORY                          │
├─────────────────────────────────────────────────────────────┤
│  RAM4 Cartridge can contain ONE of these types:             │
│                                                              │
│  Option A: Voice & Performance Memory                        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  • 64 Voice Memories                                │    │
│  │  • 32 Performance Memories                          │    │
│  │  • 2 Micro Tuning Memories                          │    │
│  │  • 1 System Setup Memory                            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Option B: Fractional Scaling Memory                         │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  • 64 Fractional Scaling sets                       │    │
│  │  • (One per Internal Voice)                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Option C: Micro Tuning Memory                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  • 63 Micro Tuning tables                           │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                ROM CARTRIDGE (Supplied)                      │
├─────────────────────────────────────────────────────────────┤
│  Bank 1: Voice & Performance (Factory preset copy)          │
│  Bank 2: Voice & Performance (Additional sounds)            │
│  Bank 3: Fractional Scaling                                 │
│  Bank 4: Micro Tuning (may be Equal Temperament)            │
└─────────────────────────────────────────────────────────────┘
```

---

## Memory Types Detail

### Voice Memory
- **Size**: 155 bytes (unpacked VCED)
- **Count**: 64 per bank
- **Contents**: All operator parameters, global parameters, voice name

### Performance Memory
- **Size**: ~94 bytes
- **Count**: 32 per bank
- **Contents**: Voice combinations, controller settings, pan, tuning

### System Setup Memory
- **Size**: ~20 bytes
- **Count**: 1 per bank
- **Contents**: MIDI settings, master tune, cartridge bank selection

### Micro Tuning Memory
- **Size**: 12 bytes + name
- **Count**: 2 internal, 63 cartridge
- **Contents**: 12 cent offsets (one per pitch class)

### Fractional Scaling Memory
- **Size**: ~44 bytes per voice (43 three-note groups × 1 byte)
- **Count**: 64 per cartridge
- **Contents**: Level values for each keyboard zone

---

## Memory Protection

### Power-On State
- Both Internal and Cartridge Memory Protect: **ON**
- Must disable before storing

### Disabling Memory Protect

```
1. Press UTILITY button (14)
2. Navigate to Memory Protect display
3. Set Internal/Cartridge to OFF
4. Proceed with store operation
```

---

## Voice Selection

### Internal Voices

| Button State | Available Voices |
|--------------|------------------|
| 1~32/33~64 OFF | Voices 1-32 |
| 1~32/33~64 ON | Voices 33-64 |

### Cartridge Voices

| Program Change | Location |
|----------------|----------|
| 0-63 | Internal Memory |
| 64-127 | Cartridge Memory |

---

## Memory Operations

### Voice Store

```
1. Edit voice in Voice Edit Mode
2. Press STORE button
3. Select destination (1-64, INT or CRT)
4. Confirm with YES
```

### Performance Store

```
1. Edit performance in Performance Edit Mode
2. Press STORE button
3. Select destination (1-32, INT or CRT)
4. Confirm with YES
```

### Bulk Load from Cartridge

```
1. Insert RAM cartridge
2. Select Bank (button 15)
3. Execute Load function
4. Option: With or without System Setup
```

---

## Edit Buffer Behavior

### Voice Edit Buffer
- Loaded when voice is selected
- Modified during editing
- Original copied to Compare buffer on first edit
- Must be stored to persist

### Performance Edit Buffer
- Loaded when performance is selected
- Modified during editing
- Must be stored to persist
- Note: Edit/Compare not available (except for Micro Tuning)

---

## Initialized Memory

### Init Voice
- All operators at default settings
- Useful starting point for new sounds

### Init Performance
- Single mode, default settings
- Clean slate for performance creation

Access via Button 14 (Utility) → Initialize

---

## Cartridge Formatting

RAM cartridges must be formatted before first use:

### Format Types

| Type | Contents After Format |
|------|----------------------|
| Voice & Performance | Empty V&P structure |
| Fractional Scaling | Empty FS structure |
| Micro Tuning | Empty MT structure |

### Format Procedure

```
1. Insert blank RAM cartridge
2. Button 16 → Format display
3. Select format type
4. Confirm with YES
5. Wait for completion
```

**Warning**: Formatting erases all cartridge data

---

## Disk Memory (FD Model Only)

### Disk Format
- 3.5" micro floppy disks
- Must be formatted before first use

### Storable Data Types

| Source | Destination |
|--------|-------------|
| Internal V&P | Disk file |
| Cartridge V&P | Disk file |
| Cartridge FS | Disk file |
| Cartridge MT | Disk file |
| MIDI Data (external) | Disk file (up to 20KB) |

### File Operations

```
Save:   Internal/Cartridge → Disk
Load:   Disk → Internal/Cartridge
Delete: Remove file from disk
```

### Disk Write Protection
- Physical tab on disk
- Prevents accidental overwrites

---

## Memory Dependencies

### Fractional Scaling Dependency
- FS data stored only in cartridge
- Must have cartridge inserted to use FS with Internal voices
- LCD warning symbol if cartridge missing

### Micro Tuning Dependency
- Cartridge tunings (3-63+) require cartridge
- User 1 & 2 stored in Internal Memory
- Presets (1-11) always available in ROM

---

## SysEx Memory Dumps

### Requestable Data

| Data Type | Request Format | Response Size |
|-----------|---------------|---------------|
| Single Voice (Edit Buffer) | F0 43 2n 00 F7 | 163 bytes |
| 32 Voices | F0 43 2n 09 F7 | 4104 bytes |
| ACED (DX7II extensions) | F0 43 2n 06 F7 | 43 bytes |

### Transmittable Data

All above plus:
- System Setup
- Performance data
- Micro Tuning data

---

## Factory Reset

To restore factory Internal Memory:

```
1. Insert supplied ROM cartridge
2. Select Bank 1
3. Load cartridge to Internal
4. Include System Setup: YES
```
