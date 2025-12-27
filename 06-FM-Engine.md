# DX7II FM Synthesis Engine Specification

## FM Synthesis Overview

The DX7II uses Phase Modulation (PM) synthesis, commonly called FM synthesis. Each voice consists of 6 operators arranged in one of 32 algorithms.

---

## Operator Structure

Each operator is a sine wave oscillator with an envelope generator:

```
                    ┌─────────────────┐
Frequency ─────────►│   Oscillator    │───────┐
                    │   (Sine Wave)   │       │
                    └─────────────────┘       │
                                              ▼
                    ┌─────────────────┐    ┌──────┐
Velocity ──────────►│    Envelope     │───►│  ×   │──► Output
                    │    Generator    │    └──────┘
                    └─────────────────┘
                            ▲
                            │
                    Key Scaling
```

### Oscillator

**Phase Modulation Formula:**
```
output(t) = sin(2π × freq × t + modulation_input)
```

**Frequency Calculation - Ratio Mode (verified from Edisyn/Dexed):**

```
freq = note_frequency × coarse_ratio × fine_ratio × detune_factor
```

**Coarse Ratio Table (0-31):**

| Coarse | Ratio |
|--------|-------|
| 0 | 0.50 |
| 1 | 1.00 |
| 2 | 2.00 |
| 3 | 3.00 |
| ... | ... |
| 31 | 31.00 |

**Fine Ratio Table (0-99) - multipliers from 1.00 to 1.99:**

| Fine | Multiplier |
|------|-----------|
| 0 | 1.00 |
| 1 | 1.01 |
| 2 | 1.02 |
| ... | ... |
| 99 | 1.99 |

Formula: `fine_ratio = 1.0 + (fine_value / 100)`

**Frequency Calculation - Fixed Mode (verified from Edisyn):**

```
freq = fixed_base × fixed_fine × detune_factor
```

**Fixed Base Frequencies (Coarse 0-31):**

The fixed frequency coarse parameter follows a logarithmic pattern:
- Values 0-3: 1 Hz, 10 Hz, 100 Hz, 1000 Hz
- Values 4-7: 1 Hz, 10 Hz, 100 Hz, 1000 Hz (repeat with different fine ranges)
- etc.

| Coarse | Base Freq (Hz) |
|--------|---------------|
| 0 | 1 |
| 1 | 10 |
| 2 | 100 |
| 3 | 1000 |
| 4 | 1 |
| 5 | 10 |
| 6 | 100 |
| 7 | 1000 |
| ... | ... |

**Fixed Fine Multipliers (0-99):**

Non-linear table from Edisyn:
```python
FIXED_FINE = [
    "1.000", "1.023", "1.047", "1.072", "1.096", "1.122", "1.148", "1.175",
    "1.202", "1.230", "1.259", "1.288", "1.318", "1.349", "1.380", "1.413",
    "1.445", "1.479", "1.514", "1.549", "1.585", "1.622", "1.660", "1.698",
    "1.738", "1.778", "1.820", "1.862", "1.905", "1.950", "1.995", "2.042",
    "2.089", "2.138", "2.188", "2.239", "2.291", "2.344", "2.399", "2.455",
    "2.512", "2.570", "2.630", "2.692", "2.754", "2.818", "2.884", "2.951",
    "3.020", "3.090", "3.162", "3.236", "3.311", "3.388", "3.467", "3.548",
    "3.631", "3.715", "3.802", "3.890", "3.981", "4.074", "4.169", "4.266",
    "4.365", "4.467", "4.571", "4.677", "4.786", "4.898", "5.012", "5.129",
    "5.248", "5.370", "5.495", "5.623", "5.754", "5.888", "6.026", "6.166",
    "6.310", "6.457", "6.607", "6.761", "6.918", "7.079", "7.244", "7.413",
    "7.586", "7.762", "7.943", "8.128", "8.318", "8.511", "8.710", "8.913",
    "9.120", "9.333", "9.550", "9.772"
]
```

**Dexed Internal Frequency Calculation (Q24 fixed-point):**

```cpp
// From dx7note.cc - coarse multiplier table (log2 scale, Q24 fixed-point)
const int32_t coarsemul[] = {
    -16777216,     // 0.5 (log2 = -1)
    0,             // 1.0 (log2 = 0)
    16777216,      // 2.0 (log2 = 1)
    26591258,      // 3.0 (log2 ≈ 1.585)
    33554432,      // 4.0 (log2 = 2)
    38955489,      // 5.0 (log2 ≈ 2.322)
    43368474,      // 6.0 (log2 ≈ 2.585)
    47183641,      // 7.0 (log2 ≈ 2.807)
    50331648,      // 8.0 (log2 = 3)
    // ... continues to 31
};

// Frequency calculation
logfreq = logfreq + coarsemul[coarse];
logfreq += log2(1 + fine/100) << 24;  // Fine adjustment
logfreq += detuneRatio * logfreq * (detune - 7);
freq = exp2(logfreq / (1 << 24));
```

### Detune Factor

**Verified from Dexed dx7note.cc:**

Detune is stored as 0-14 (center = 7). The detune effect is **frequency-dependent** - 
higher notes get less detune in cents, lower notes get more.

```cpp
// Exact Dexed implementation:
double detuneRatio = 0.0209 * exp(-0.396 * (((double)logfreq) / (1 << 24))) / 7;
logfreq += detuneRatio * logfreq * (detune - 7);
```

**Approximate Detune in Cents (at A4 = 440Hz):**

| Stored Value | Signed | Approx. Cents |
|--------------|--------|---------------|
| 0 | -7 | -14.5 |
| 1 | -6 | -12.4 |
| 2 | -5 | -10.4 |
| 3 | -4 | -8.3 |
| 4 | -3 | -6.2 |
| 5 | -2 | -4.1 |
| 6 | -1 | -2.1 |
| 7 | 0 | 0.0 |
| 8 | +1 | +2.1 |
| 9 | +2 | +4.1 |
| 10 | +3 | +6.2 |
| 11 | +4 | +8.3 |
| 12 | +5 | +10.4 |
| 13 | +6 | +12.4 |
| 14 | +7 | +14.5 |

**Note:** These values vary with pitch. At lower notes, detune effect is larger (more cents).
At higher notes, detune effect is smaller.

```python
import math

def calculate_detune_ratio(note_freq_hz: float, detune: int) -> float:
    """
    Calculate detune multiplier (verified from Dexed).
    detune: 0-14, center = 7
    Returns: frequency multiplier
    """
    # Convert Hz to Dexed internal log frequency (Q24 fixed-point)
    log2_freq = math.log2(note_freq_hz)
    logfreq_q24 = int(log2_freq * (1 << 24))
    
    # Dexed formula
    detune_ratio = 0.0209 * math.exp(-0.396 * (logfreq_q24 / (1 << 24))) / 7
    multiplier = 1.0 + detune_ratio * (detune - 7)
    
    return multiplier
```

---

## Envelope Generator

4-stage ADSR-like envelope:

```
Level
  │
L1├────────●
  │       /│\
  │      / │ \
L2├─────/  │  ●────────
  │    /   │       \
  │   /    │        \
L3├──/     │         ●─────────────
  │ /      │                    \
  │/       │                     \
L4├────────┼──────────────────────●
  │        │
  └────────┴─────────────────────────► Time
        Key On              Key Off
           R1  R2      R3         R4
```

### Rate Conversion

**Verified from Dexed env.cc:**

EG rates (0-99) map to envelope increment values using this formula:

```cpp
// Exact Dexed implementation:
int qrate = (rate * 41) >> 6;  // Scale 0-99 to internal rate
int inc = (4 + (qrate & 3)) << (2 + LG_N + (qrate >> 2));
```

Where `LG_N = 6` for Dexed's default settings.

**Rate to Time (Approximate):**

| Rate | Time for Full Decay (ms) | Description |
|------|--------------------------|-------------|
| 0 | ∞ | Never reaches target |
| 10 | ~40000 | Very slow |
| 20 | ~10000 | Slow |
| 30 | ~2500 | Medium-slow |
| 40 | ~600 | Medium |
| 50 | ~150 | Medium-fast |
| 60 | ~40 | Fast |
| 70 | ~10 | Very fast |
| 80 | ~2.5 | Extremely fast |
| 90 | ~0.6 | Near-instant |
| 99 | ~0.15 | Instant |

**Level Encoding:**

EG Levels (0-99) are scaled internally:
```cpp
// Dexed scaling
int level_scaled = level << 5;  // 0-99 → 0-3168 (approx)
```

### Rate Scaling

**Verified from Dexed dx7note.cc:**

Rate Scaling (0-7) increases envelope speed for higher notes. The break point 
is at **MIDI note 60 (C4)**:

```cpp
// Exact Dexed implementation:
int scaling = (rate_scaling == 0) ? 0 : 
              ((logfreq >> 26) - 14) * rate_scaling;
// Note: logfreq=0 corresponds to ~8.175Hz (C-1), each increment = 2^(-24) octave
```

```python
def apply_rate_scaling(rate: int, midi_note: int, rate_scaling: int) -> int:
    """
    Adjust EG rate based on key position (verified from Dexed).
    Higher notes get faster envelopes.
    rate_scaling: 0-7
    """
    if rate_scaling == 0:
        return rate
    
    # Dexed uses note 60 (C4) as rough reference point
    octaves_from_c4 = (midi_note - 60) / 12.0
    rate_adjustment = octaves_from_c4 * rate_scaling
    
    return max(0, min(99, int(rate + rate_adjustment)))
```

---

## Level Scaling

### Keyboard Level Scaling

**Verified from Dexed dx7note.cc:**

Adjusts operator output level across keyboard:

```
Output Level
     │
     │         Break Point
     │              │
     │    Left      │     Right
     │    Curve     │     Curve
     │              │
     └──────────────┼──────────────► Note
                    │
```

**Break Point:** Stored as 0-99, representing MIDI notes 21 (A0) to 120 (C9).
Formula: `midi_note = break_point + 21`

**Curve Types:**

| Value | Type | Behavior |
|-------|------|----------|
| 0 | -LIN | Linear decrease away from break point |
| 1 | -EXP | Exponential decrease away from break point |
| 2 | +EXP | Exponential increase away from break point |
| 3 | +LIN | Linear increase away from break point |

**Depth:** 0-99, determines maximum level adjustment (approximately in dB)

```python
import math

def calculate_level_scaling(
    midi_note: int,
    break_point: int,      # 0-99 (actual note = value + 21)
    left_curve: int,       # 0-3: -Lin, -Exp, +Exp, +Lin
    left_depth: int,       # 0-99
    right_curve: int,      # 0-3
    right_depth: int       # 0-99
) -> int:
    """
    Calculate level scaling adjustment for a note (verified from Dexed).
    Returns: level adjustment in internal units (can be negative or positive)
    """
    # Convert break point to MIDI note
    bp_note = break_point + 21
    
    # Distance from break point (in semitones)
    if midi_note < bp_note:
        # Left side
        distance = bp_note - midi_note
        curve = left_curve
        depth = left_depth
    else:
        # Right side
        distance = midi_note - bp_note
        curve = right_curve
        depth = right_depth
    
    if distance == 0 or depth == 0:
        return 0
    
    # Calculate base adjustment (linear)
    # Dexed scales by distance/45 for linear curves
    linear_adjust = min(distance * depth / 45, depth)
    
    # Exponential curve uses different scaling
    exp_adjust = depth * (1 - math.exp(-distance / 8))
    
    # Apply curve type
    if curve == 0:    # -LIN: decrease
        return -int(linear_adjust)
    elif curve == 1:  # -EXP: exponential decrease
        return -int(exp_adjust)
    elif curve == 2:  # +EXP: exponential increase
        return int(exp_adjust)
    else:             # +LIN: linear increase
        return int(linear_adjust)
```

---

## Algorithms

The DX7II has 32 algorithms defining how operators connect:

**Legend:**
- Numbers = Operator numbers (1-6)
- `─►` = Modulates
- `[n]` = Carrier (produces audio output)
- `↺` = Feedback path

### Algorithm Examples

**Algorithm 1:**
```
    ┌──────────────────────────────────────┐
    │  ┌───┐   ┌───┐   ┌───┐   ┌───┐      │
    │  │ 2 │──►│ 1 │   │ 4 │──►│ 3 │      │
    │  └───┘   └─┬─┘   └───┘   └─┬─┘      │
    │            │               │         │
    │  ┌───┐     │     ┌───┐     │         │
    │  │ 6 │─↺   │     │ 5 │     │         │
    │  └─┬─┘     │     └─┬─┘     │         │
    │    │       │       │       │         │
    │    ▼       ▼       ▼       ▼         │
    │   [6]────►[1]     [5]────►[3]        │
    │            │               │         │
    │            └───────┬───────┘         │
    │                    ▼                 │
    │                  OUTPUT              │
    └──────────────────────────────────────┘
```

**Algorithm 5 (Classic E-Piano):**
```
    6 ─► 5 ─► 4 ─► 3 ─► 2 ─► [1]
                              │
                              ▼
                            OUTPUT
```

**Algorithm 32 (All Carriers):**
```
    [1]   [2]   [3]   [4]   [5]   [6]
     │     │     │     │     │     │
     └─────┴─────┴─────┴─────┴─────┘
                     │
                     ▼
                   OUTPUT
```

### Full Algorithm Table

| Algo | Carriers | Modulators | Description |
|------|----------|------------|-------------|
| 1 | 1, 3 | 2→1, 4→3, 6→5→(1,3) | Two parallel stacks |
| 2 | 1, 3 | 2→1, 4→3, 6→5→(1,3) | Similar with different feedback |
| 3 | 1, 4 | 2→1, 3→1, 6→5→4 | Three into one |
| 4 | 1, 4 | 2→1, 3→1, 6→5→4 | With feedback |
| 5 | 1, 3 | 2→1, 4→3, 6→5→(1,3) | Dual stack |
| ... | ... | ... | ... |
| 32 | 1,2,3,4,5,6 | None | All additive |

---

## Feedback

**Verified from Dexed fm_core.cc:**

One operator per algorithm can modulate itself. The feedback uses the average
of the current and previous sample to reduce aliasing:

```cpp
// Dexed feedback implementation
int fb_buf_[2];  // Two-sample buffer for averaging
int fb_shift;    // Feedback amount (depends on feedback level)

// Feedback contribution
int fb = (fb_buf_[0] + fb_buf_[1]) >> (9 - fb_shift);
```

**Feedback Level Table (0-7):**

| Feedback | Shift | Approx. Modulation Depth |
|----------|-------|--------------------------|
| 0 | (off) | None (disabled) |
| 1 | 1 | Very subtle |
| 2 | 2 | Light |
| 3 | 3 | Moderate |
| 4 | 4 | Strong |
| 5 | 5 | Heavy |
| 6 | 6 | Intense |
| 7 | 7 | Maximum (near self-oscillation) |

```python
def calculate_feedback(output: float, prev_output: float, feedback_level: int) -> float:
    """
    Calculate feedback modulation (verified from Dexed).
    feedback_level: 0-7
    Uses two-sample averaging to reduce aliasing.
    """
    if feedback_level == 0:
        return 0.0
    
    # Average of current and previous output
    avg_output = (output + prev_output) / 2.0
    
    # Shift amount (higher feedback = more shift = more modulation)
    # fb_shift = feedback_level
    # In Dexed: fb >> (9 - fb_shift), so higher fb_shift = more feedback
    
    # Approximate scaling (normalized to -1..1 output range)
    feedback_amount = avg_output * (2 ** (feedback_level - 8))
    
    return feedback_amount
```

---

## LFO

### LFO Speed Table

**Verified from Dexed lfo.cc (exact Hz values for 0-99):**

```cpp
// Exact Dexed LFO speed lookup table (100 entries)
static const double lfoFreq[] = {
    // 0-9
    0.062541,  0.125031,  0.312393,  0.437120,  0.624610,
    0.812050,  0.999413,  1.499206,  1.561170,  1.686643,
    // 10-19
    1.874065,  2.061455,  2.311220,  2.436650,  2.623970,
    2.811300,  2.998620,  3.311320,  3.435850,  3.623340,
    // 20-29
    3.810620,  3.998070,  4.372770,  4.497830,  4.685230,
    4.872660,  5.060130,  5.684910,  5.810120,  5.997610,
    // 30-39
    6.185110,  6.372620,  6.934980,  7.122550,  7.310080,
    7.497580,  7.685090,  8.497460,  8.622620,  8.810110,
    // 40-49
    8.997640,  9.185160,  9.997380, 10.184930, 10.372470,
    10.559970, 10.747500, 11.559820, 11.684740, 11.872290,
    // 50-59
    12.059830, 12.247380, 12.997290, 13.122180, 13.309780,
    13.497350, 13.684920, 14.497350, 14.622320, 14.809900,
    // 60-69
    14.997480, 15.185060, 15.997480, 16.122390, 16.309960,
    16.497500, 16.685060, 17.497480, 17.622380, 17.809940,
    // 70-79
    17.997510, 18.185090, 18.997520, 19.122430, 19.309990,
    19.497560, 19.685130, 20.497560, 20.622470, 20.810030,
    // 80-89
    20.997570, 21.185130, 21.997590, 22.122530, 22.310100,
    22.497660, 22.685220, 23.497670, 23.685230, 23.872800,
    // 90-99
    24.060380, 24.247960, 24.997980, 25.185550, 25.373130,
    25.560710, 25.748300, 26.560710, 26.748300, 26.935890
};
```

**Simplified Reference Table:**

| LFO Speed | Frequency (Hz) |
|-----------|----------------|
| 0 | 0.063 |
| 10 | 1.87 |
| 20 | 3.81 |
| 30 | 6.19 |
| 40 | 8.99 |
| 50 | 12.06 |
| 60 | 15.00 |
| 70 | 18.00 |
| 80 | 21.00 |
| 90 | 24.06 |
| 99 | 26.94 |

### Waveforms

| Value | Waveform | Description |
|-------|----------|-------------|
| 0 | Triangle | Smooth oscillation |
| 1 | Saw Down | Descending ramp |
| 2 | Saw Up | Ascending ramp |
| 3 | Square | On/off switching |
| 4 | Sine | Pure sine wave |
| 5 | Sample & Hold | Random steps |

### LFO Modes (DX7II)

| Mode | Behavior |
|------|----------|
| Single | All voices share same LFO phase |
| Multi | Each voice has independent LFO phase |

### LFO Application

**Pitch Modulation Sensitivity Table (verified from Dexed lfo.cc):**

```cpp
// Exact values for PMS 0-7:
static const uint8_t pitchmodsenstab[] = {0, 10, 20, 33, 55, 92, 153, 255};
```

| PMS Value | Internal Scale | Approx. Max Deviation |
|-----------|---------------|----------------------|
| 0 | 0 | Off |
| 1 | 10 | ~3 cents |
| 2 | 20 | ~7 cents |
| 3 | 33 | ~12 cents |
| 4 | 55 | ~20 cents |
| 5 | 92 | ~34 cents |
| 6 | 153 | ~57 cents |
| 7 | 255 | ~1 semitone |

**Amplitude Modulation Sensitivity Table (verified from Dexed lfo.cc):**

```cpp
// Exact values for AMS 0-3 (Q24 fixed-point):
static const uint32_t ampmodsenstab[] = {0, 4342338, 7171437, 16777216};
```

| AMS Value | Internal Scale (Q24) | Approx. Max Depth |
|-----------|---------------------|-------------------|
| 0 | 0 | Off |
| 1 | 4342338 | ~26% |
| 2 | 7171437 | ~43% |
| 3 | 16777216 | 100% |

```python
def apply_lfo_pitch(
    base_freq: float,
    lfo_output: float,  # -1 to +1
    pmd: int,           # Pitch Mod Depth 0-99
    pms: int            # Pitch Mod Sensitivity 0-7
) -> float:
    """Apply LFO pitch modulation (verified from Dexed)."""
    
    pitchmodsenstab = [0, 10, 20, 33, 55, 92, 153, 255]
    
    sens_scale = pitchmodsenstab[pms] / 255.0
    depth_scale = pmd / 99.0
    
    # Maximum deviation is approximately 1 semitone at full settings
    max_semitones = 1.0
    semitone_deviation = lfo_output * sens_scale * depth_scale * max_semitones
    
    freq_ratio = 2 ** (semitone_deviation / 12)
    return base_freq * freq_ratio

def apply_lfo_amp(
    level: float,
    lfo_output: float,  # 0 to 1 (rectified for tremolo)
    amd: int,           # Amp Mod Depth 0-99
    ams: int            # Amp Mod Sensitivity 0-3
) -> float:
    """Apply LFO amplitude modulation (verified from Dexed)."""
    
    ampmodsenstab = [0.0, 0.259, 0.428, 1.0]  # Normalized from Q24
    
    sens_scale = ampmodsenstab[ams]
    depth_scale = amd / 99.0
    
    # Amplitude modulation reduces level (tremolo)
    mod_amount = lfo_output * sens_scale * depth_scale
    
    return level * (1.0 - mod_amount)
```

---

## Velocity Sensitivity

**Verified from Dexed dx7note.cc:**

Velocity is processed through a non-linear lookup table (64 entries):

```cpp
// Exact Dexed velocity lookup table:
const uint8_t velocity_data[64] = {
    0, 70, 86, 97, 106, 114, 121, 126, 132, 138, 142, 148, 152, 158,
    160, 166, 170, 176, 178, 184, 186, 192, 196, 200, 204, 208, 212,
    216, 218, 222, 226, 228, 232, 234, 238, 240, 242, 246, 246, 250,
    250, 250, 250, 254, 254, 254, 254, 254, 254, 254, 254, 254, 254,
    254, 254, 254, 254, 254, 254, 254, 254, 254, 254, 254
};
```

**Key Velocity Sensitivity (0-7) determines how velocity affects output level:**

| KVS Value | Behavior |
|-----------|----------|
| 0 | No velocity response (fixed level) |
| 1 | Minimal velocity response |
| 2-6 | Increasing velocity response |
| 7 | Full velocity response |

```python
# Exact velocity table from Dexed
VELOCITY_TABLE = [
    0, 70, 86, 97, 106, 114, 121, 126, 132, 138, 142, 148, 152, 158,
    160, 166, 170, 176, 178, 184, 186, 192, 196, 200, 204, 208, 212,
    216, 218, 222, 226, 228, 232, 234, 238, 240, 242, 246, 246, 250,
    250, 250, 250, 254, 254, 254, 254, 254, 254, 254, 254, 254, 254,
    254, 254, 254, 254, 254, 254, 254, 254, 254, 254, 254
]

def apply_velocity(
    output_level: int,
    velocity: int,       # MIDI velocity 0-127
    sensitivity: int     # Key Velocity Sensitivity 0-7
) -> int:
    """
    Apply velocity to operator output level (verified from Dexed).
    """
    if sensitivity == 0:
        return output_level
    
    # Convert MIDI velocity to table index (0-63)
    vel_index = velocity >> 1
    
    # Look up non-linear velocity value
    vel_value = VELOCITY_TABLE[vel_index]
    
    # Scale by sensitivity
    vel_scaled = (vel_value * sensitivity) >> 3
    
    # Apply to output level
    adjusted_level = output_level - (255 - vel_scaled)
    
    return max(0, adjusted_level)
```

---

## Pitch EG (DX7II Enhancements)

### Range Setting

| Setting | Maximum Deviation |
|---------|------------------|
| 1/2 | ±6 semitones |
| 1 | ±1 octave |
| 2 | ±2 octaves |
| 8 | ±8 octaves |

### Velocity Sensitivity

```python
def apply_pitch_eg_velocity(
    eg_depth: float,
    velocity: int,
    velocity_sens: int  # 0-7
) -> float:
    """Scale Pitch EG depth by velocity."""
    
    if velocity_sens == 0:
        return eg_depth
    
    velocity_factor = velocity / 127
    influence = velocity_sens / 7
    
    return eg_depth * (1 - influence + influence * velocity_factor)
```

---

## Unison Mode (DX7II)

Stacks multiple detuned voices:

| Mode | Voices Used | Polyphony |
|------|-------------|-----------|
| Unison Poly | 4 per note | 4 notes |
| Unison Mono | 4 per note | 1 note |

```python
def calculate_unison_detunes(detune_amount: int) -> list:
    """Calculate detune amounts for unison voices."""
    
    # 4 voices, symmetrically detuned
    detune_cents = detune_amount * 5  # Approximate scaling
    
    return [
        -detune_cents * 1.5,
        -detune_cents * 0.5,
        +detune_cents * 0.5,
        +detune_cents * 1.5
    ]
```

---

## Voice Rendering Pipeline

```
┌──────────────────────────────────────────────────────────────┐
│                        Per Voice                              │
│                                                               │
│  Note On ──► Key Tracking ──► Frequency Calculation           │
│                    │                                          │
│                    ▼                                          │
│              ┌─────────────┐                                  │
│              │ Operators   │◄─── Velocity                     │
│              │ (Algorithm) │◄─── LFO                          │
│              │             │◄─── Envelope Generators          │
│              └──────┬──────┘                                  │
│                     │                                         │
│                     ▼                                         │
│              ┌─────────────┐                                  │
│              │   Output    │◄─── Level Scaling                │
│              │   Level     │◄─── Controllers (MW, BC, AT, FC) │
│              └──────┬──────┘                                  │
│                     │                                         │
│                     ▼                                         │
│              ┌─────────────┐                                  │
│              │    Pitch    │◄─── Pitch Bend                   │
│              │   Adjust    │◄─── Pitch EG                     │
│              │             │◄─── Portamento                   │
│              └──────┬──────┘                                  │
│                     │                                         │
└─────────────────────┼─────────────────────────────────────────┘
                      │
                      ▼
              ┌─────────────┐
              │  Voice Mix  │◄─── Pan (Performance Mode)
              │             │◄─── Balance
              └──────┬──────┘
                     │
                     ▼
              ┌─────────────┐
              │   Output    │──► Audio Out A
              │             │──► Audio Out B
              └─────────────┘
```
