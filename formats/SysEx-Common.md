# SysEx-Common - Yamaha DX7/DX7II SysEx Fundamentals

> **Source:** Verified against Dexed source, YamahaSynthFileFormats, MIDI spec
> **Applies to:** DX7, DX7II, DX7IID, DX7IIFD, TX7, TX802

## SysEx Header Structure

### Universal Yamaha Header

```
Byte    Content         Description
----    -------         -----------
0       F0              SysEx Start (always)
1       43              Yamaha Manufacturer ID
2       ss nn           Sub-Status + Device Number (combined byte)
3       ff              Format ID
4-5     cc cc           Byte Count (MSB:LSB)
...     [data]          Format-specific data
n-1     cs              Checksum
n       F7              SysEx End
```

### Sub-Status + Device Number (Byte 2)

```
  Bits:  [  s  s  s  |  n  n  n  n ]
          7  6  5  4    3  2  1  0
  
  sss = Sub-status (0-7)
  nnnn = Device number (0-15)
```

| Sub-Status | Meaning |
|------------|---------|
| 0 | Bulk dump (complete data) |
| 1 | Parameter change (single value) |
| 2 | Dump request |

**Examples:**
- `0x00` = Bulk dump, device 0
- `0x10` = Parameter change, device 0
- `0x03` = Bulk dump, device 3
- `0x20` = Dump request, device 0

---

## Format IDs

### DX7 Original

| ID | Format | Size (data) | Description |
|----|--------|-------------|-------------|
| 0x00 | VCED | 155 | Single voice edit buffer |
| 0x09 | VMEM | 4096 | 32-voice bank (32 × 128) |

### DX7II Additional

| ID | Format | Size (data) | Description |
|----|--------|-------------|-------------|
| 0x05 | ACED | 73 | Single voice additional data (DX7II extensions) |
| 0x06 | AMEM | 1120 | 32-voice additional data (32 × 35) |
| 0x7E | PMEM | 1632 | 32-performance bank (32 × 51) |

---

## Byte Count Encoding

The byte count is encoded as **7-bit packed MSB:LSB**:

```c
uint16_t byte_count = (data_size);  // Does NOT include checksum

uint8_t msb = (byte_count >> 7) & 0x7F;
uint8_t lsb = byte_count & 0x7F;
```

### Common Byte Counts

| Format | Data Size | MSB | LSB | Hex |
|--------|-----------|-----|-----|-----|
| VCED | 155 | 0x01 | 0x1B | 01 1B |
| VMEM | 4096 | 0x20 | 0x00 | 20 00 |
| ACED | 73 | 0x00 | 0x49 | 00 49 |
| AMEM | 1120 | 0x08 | 0x60 | 08 60 |
| PMEM | 1642 | 0x0C | 0x6A | 0C 6A |

### Decoding Byte Count

```c
uint16_t decode_byte_count(uint8_t msb, uint8_t lsb) {
    return ((msb & 0x7F) << 7) | (lsb & 0x7F);
}
```

---

## Checksum Calculation

### Algorithm (Verified from Dexed)

The checksum is calculated over **data bytes only** (not header or byte count).

```c
uint8_t calculate_checksum(const uint8_t* data, size_t length) {
    uint8_t sum = 0;
    for (size_t i = 0; i < length; i++) {
        sum += data[i];
    }
    // Two's complement of lower 7 bits
    return (-sum) & 0x7F;
}
```

### Verification

```c
bool verify_checksum(const uint8_t* data, size_t length, uint8_t checksum) {
    uint8_t sum = 0;
    for (size_t i = 0; i < length; i++) {
        sum += data[i];
    }
    sum += checksum;
    return (sum & 0x7F) == 0;  // Valid if lower 7 bits are zero
}
```

---

## Complete SysEx Message Sizes

| Format | Header | Data | Checksum | End | Total |
|--------|--------|------|----------|-----|-------|
| VCED | 6 | 155 | 1 | 1 | 163 |
| VMEM | 6 | 4096 | 1 | 1 | 4104 |
| ACED | 6 | 73 | 1 | 1 | 81 |
| AMEM | 6 | 1120 | 1 | 1 | 1128 |
| PMEM | 6+10 | 1632 | 1 | 1 | 1650* |

*PMEM includes a 10-byte classification name after byte count.

---

## SysEx Examples

### VCED (Single Voice)

```
F0 43 00 00 01 1B [155 bytes] [cs] F7
│  │  │  │  │  │
│  │  │  │  └──┴─ Byte count: 155
│  │  │  └─────── Format: VCED
│  │  └────────── Device 0, Bulk dump
│  └───────────── Yamaha
└──────────────── SysEx start
```

### VMEM (32-Voice Bank)

```
F0 43 00 09 20 00 [4096 bytes] [cs] F7
│  │  │  │  │  │
│  │  │  │  └──┴─ Byte count: 4096
│  │  │  └─────── Format: VMEM
│  │  └────────── Device 0, Bulk dump
│  └───────────── Yamaha
└──────────────── SysEx start
```

### ACED (DX7II Voice Extensions)

```
F0 43 00 05 00 49 [73 bytes] [cs] F7
│  │  │  │  │  │
│  │  │  │  └──┴─ Byte count: 73
│  │  │  └─────── Format: ACED
│  │  └────────── Device 0, Bulk dump
│  └───────────── Yamaha
└──────────────── SysEx start
```

---

## Parameter Change Messages

For real-time editing, DX7 uses parameter change messages instead of bulk dumps:

```
F0 43 1n gg pp vv F7
│  │  │  │  │  └─── New value (0-127)
│  │  │  │  └────── Parameter number
│  │  │  └───────── Parameter group
│  │  └──────────── Device n, Sub-status 1 (param change)
│  └─────────────── Yamaha
└────────────────── SysEx start
```

### Parameter Groups

| Group | Description |
|-------|-------------|
| 0x00-0x7F | Voice parameters |
| 0x01-0x7F | Extended parameters (DX7II) |

---

## Dump Request Messages

To request a SysEx dump from the synth:

```
F0 43 2n ff F7
│  │  │  └───── Format ID to request
│  │  └──────── Device n, Sub-status 2 (dump request)
│  └─────────── Yamaha
└────────────── SysEx start
```

**Examples:**
- `F0 43 20 00 F7` - Request VCED from device 0
- `F0 43 20 09 F7` - Request VMEM (32 voices) from device 0
- `F0 43 20 05 F7` - Request ACED from device 0 (DX7II)

---

## C Parser Implementation

```c
typedef enum {
    YAMAHA_FORMAT_VCED = 0x00,
    YAMAHA_FORMAT_ACED = 0x05,
    YAMAHA_FORMAT_AMEM = 0x06,
    YAMAHA_FORMAT_VMEM = 0x09,
    YAMAHA_FORMAT_PMEM = 0x7E
} YamahaFormat;

typedef struct {
    uint8_t manufacturer;     // Should be 0x43
    uint8_t sub_status;       // 0=bulk, 1=param, 2=request
    uint8_t device_number;    // 0-15
    YamahaFormat format;
    uint16_t byte_count;
    const uint8_t* data;
    uint8_t checksum;
    bool valid;
} SysExMessage;

SysExMessage parse_sysex(const uint8_t* msg, size_t length) {
    SysExMessage result = {0};
    
    // Minimum message: F0 43 ss ff cc cc [1 byte] cs F7 = 9 bytes
    if (length < 9 || msg[0] != 0xF0 || msg[length-1] != 0xF7) {
        return result;
    }
    
    result.manufacturer = msg[1];
    if (result.manufacturer != 0x43) {
        return result;  // Not Yamaha
    }
    
    result.sub_status = (msg[2] >> 4) & 0x07;
    result.device_number = msg[2] & 0x0F;
    result.format = msg[3];
    result.byte_count = ((msg[4] & 0x7F) << 7) | (msg[5] & 0x7F);
    
    // Data starts at offset 6
    result.data = &msg[6];
    
    // Checksum is second-to-last byte
    result.checksum = msg[length - 2];
    
    // Verify
    result.valid = verify_checksum(result.data, result.byte_count, result.checksum);
    
    return result;
}
```

---

## File Extensions

| Extension | Content |
|-----------|---------|
| `.syx` | Raw SysEx data (with F0/F7 markers) |
| `.dx7` | DX7 voice bank (VMEM format, often without SysEx wrapper) |
| `.dx7ii` | DX7II complete voice (VMEM + AMEM) |

---

## MIDI Transmission Notes

1. **7-bit Data:** All data bytes in SysEx must be ≤ 0x7F
2. **Timing:** Allow ~10ms between large SysEx messages
3. **Device Number:** Most synths respond to 0 or "all"
4. **Buffer Limits:** Some synths have 256-byte receive buffers

---

## Related Formats

- [VCED.md](VCED.md) - 155-byte unpacked voice
- [VMEM.md](VMEM.md) - 128-byte packed voice (32-voice bank)
- [ACED.md](ACED.md) - 73-byte DX7II extensions
- [AMEM.md](AMEM.md) - 35-byte packed ACED
- [PMEM.md](PMEM.md) - 51-byte performance (DX7II only)
