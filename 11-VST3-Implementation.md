# DX7II VST3 Implementation Guide

## Overview

This document provides guidance for implementing a VST3 plugin that is compatible with Yamaha DX7II voice and performance data.

---

## Core Requirements

### Audio Processing
- Sample Rate: Support 44.1kHz, 48kHz, 96kHz
- Buffer Size: Support 64-2048 samples
- Output: Stereo (for Pan features)
- Bit Depth: 32-bit float internal processing

### Polyphony
- Voices: 16 (or configurable)
- Note stealing: Oldest note first
- EG Forced Damp: Optional per-performance

---

## Voice Architecture

### Operator Class

```cpp
class Operator {
public:
    // Oscillator
    float phase;           // 0.0 - 1.0
    float frequency;       // Hz
    int mode;             // 0=Ratio, 1=Fixed
    int coarse;           // 0-31
    int fine;             // 0-99
    int detune;           // -7 to +7
    
    // Envelope Generator
    EnvelopeGenerator eg;
    int egRates[4];       // 0-99
    int egLevels[4];      // 0-99
    int rateScaling;      // 0-7
    
    // Level Scaling
    int breakPoint;       // 0-99 (A-1 to C8)
    int leftCurve;        // 0-3
    int rightCurve;       // 0-3
    int leftDepth;        // 0-99
    int rightDepth;       // 0-99
    
    // Output
    int outputLevel;      // 0-99
    int ampModSens;       // 0-3
    int velSensitivity;   // 0-7
    
    float process(float modInput, float lfoAmp);
};
```

### Voice Class

```cpp
class DX7Voice {
public:
    Operator operators[6];
    int algorithm;        // 0-31
    int feedback;         // 0-7
    
    // LFO
    LFO lfo;
    int lfoSpeed;         // 0-99
    int lfoDelay;         // 0-99
    int lfoWave;          // 0-5
    int lfoPmd;           // 0-99
    int lfoAmd;           // 0-99
    bool lfoSync;
    int lfoMode;          // 0=Single, 1=Multi (DX7II)
    
    // Pitch EG
    PitchEnvelope pitchEG;
    int pitchEGRange;     // 0-3 (DX7II)
    int pitchEGVelocity;  // 0-7 (DX7II)
    
    // Key Mode
    int keyMode;          // 0-3 (DX7II)
    
    // Portamento
    int portamentoMode;   // 0-1
    int portamentoTime;   // 0-99
    
    float render(int note, int velocity, float pitchBend);
};
```

### Performance Class

```cpp
class DX7Performance {
public:
    int voiceMode;        // 0=Single, 1=Dual, 2=Split
    int voiceA;           // 0-63
    int voiceB;           // 0-63
    
    int totalVolume;      // 0-99
    int balance;          // -50 to +50
    int dualDetune;       // 0-7
    int splitPoint;       // 0-127 (MIDI note)
    
    int noteShiftA;       // -24 to +24
    int noteShiftB;       // -24 to +24
    
    bool egForcedDamp;
    
    // Pan
    int panMode;          // 0-3
    int panSelect;        // 0-2 (LFO, Vel, Key)
    int panRange;         // 0-99
    PanEnvelope panEG;
    
    // Micro Tuning
    bool microTuningA;
    bool microTuningB;
    int microTuningTable; // 0-74
    int microTuningKey;   // 0-11
    
    // Controllers
    ControllerConfig fs1, fs2, cs1, cs2;
};
```

---

## Algorithm Implementation

### Algorithm Router

```cpp
float DX7Voice::renderAlgorithm(float* opOutputs) {
    // Reset operator outputs
    float out[6] = {0};
    
    switch (algorithm) {
        case 0: // Algorithm 1
            out[5] = operators[5].process(out[5] * feedback, lfoAmp); // OP6 with FB
            out[4] = operators[4].process(out[5], lfoAmp);            // OP5
            out[1] = operators[1].process(out[4], lfoAmp);            // OP2
            out[0] = operators[0].process(out[1], lfoAmp);            // OP1 (carrier)
            out[3] = operators[3].process(out[4], lfoAmp);            // OP4
            out[2] = operators[2].process(out[3], lfoAmp);            // OP3 (carrier)
            return out[0] + out[2];
            
        // ... implement all 32 algorithms
        
        case 31: // Algorithm 32 (all carriers)
            out[5] = operators[5].process(out[5] * feedback, lfoAmp);
            for (int i = 0; i < 6; i++) {
                out[i] = operators[i].process(0, lfoAmp);
            }
            return out[0] + out[1] + out[2] + out[3] + out[4] + out[5];
    }
}
```

---

## Envelope Generator

```cpp
class EnvelopeGenerator {
public:
    enum Stage { ATTACK, DECAY1, DECAY2, SUSTAIN, RELEASE, OFF };
    Stage stage;
    float currentLevel;
    float targetLevel;
    float rate;
    
    void noteOn(int velocity) {
        stage = ATTACK;
        targetLevel = levels[0];
        rate = calculateRate(rates[0]);
    }
    
    void noteOff() {
        stage = RELEASE;
        targetLevel = levels[3];
        rate = calculateRate(rates[3]);
    }
    
    float process() {
        if (stage == OFF) return 0;
        
        // Move toward target
        float delta = (targetLevel - currentLevel) * rate;
        currentLevel += delta;
        
        // Check for stage transition
        if (abs(currentLevel - targetLevel) < 0.001) {
            advanceStage();
        }
        
        return currentLevel;
    }
    
private:
    float calculateRate(int rateParam) {
        // Convert 0-99 to actual rate
        // Higher value = faster rate
        return pow(2.0, (rateParam - 99) / 16.0);
    }
};
```

---

## LFO Implementation

```cpp
class LFO {
public:
    float phase;
    float delay;
    int waveform;
    
    float process(float speed, int wave) {
        // Advance phase
        float freq = speedToHz(speed);
        phase += freq / sampleRate;
        if (phase >= 1.0) phase -= 1.0;
        
        // Generate waveform
        switch (wave) {
            case 0: // Triangle
                return abs(phase * 4.0 - 2.0) - 1.0;
            case 1: // Saw Down
                return 1.0 - phase * 2.0;
            case 2: // Saw Up
                return phase * 2.0 - 1.0;
            case 3: // Square
                return phase < 0.5 ? 1.0 : -1.0;
            case 4: // Sine
                return sin(phase * 2.0 * M_PI);
            case 5: // Sample & Hold
                return sampleHoldValue;
        }
    }
    
private:
    float speedToHz(int speed) {
        // Approximate: 0.05 Hz to 50 Hz
        return 0.05 * pow(1000.0, speed / 99.0);
    }
};
```

---

## SysEx Handler

```cpp
class SysExHandler {
public:
    void processSysEx(const uint8_t* data, size_t length) {
        if (data[0] != 0xF0) return;  // Not SysEx
        if (data[1] != 0x43) return;  // Not Yamaha
        
        uint8_t substatus = data[2];
        uint8_t format = data[3];
        
        if ((substatus & 0xF0) == 0x00) {
            // Bulk dump
            switch (format) {
                case 0x00:
                case 0x05:
                    loadVCED(&data[6], length - 8);
                    break;
                case 0x06:
                    loadACED(&data[6], length - 8);
                    break;
                case 0x09:
                    loadVMEM(&data[6], length - 8);
                    break;
            }
        }
    }
    
    void loadVCED(const uint8_t* data, size_t length) {
        // Parse 155-byte voice edit buffer
        for (int op = 0; op < 6; op++) {
            int offset = (5 - op) * 21;  // Operators stored 6,5,4,3,2,1
            
            voice.operators[op].egRates[0] = data[offset + 0];
            voice.operators[op].egRates[1] = data[offset + 1];
            voice.operators[op].egRates[2] = data[offset + 2];
            voice.operators[op].egRates[3] = data[offset + 3];
            voice.operators[op].egLevels[0] = data[offset + 4];
            voice.operators[op].egLevels[1] = data[offset + 5];
            voice.operators[op].egLevels[2] = data[offset + 6];
            voice.operators[op].egLevels[3] = data[offset + 7];
            voice.operators[op].breakPoint = data[offset + 8];
            voice.operators[op].leftDepth = data[offset + 9];
            voice.operators[op].rightDepth = data[offset + 10];
            voice.operators[op].leftCurve = data[offset + 11];
            voice.operators[op].rightCurve = data[offset + 12];
            voice.operators[op].rateScaling = data[offset + 13];
            voice.operators[op].ampModSens = data[offset + 14];
            voice.operators[op].velSensitivity = data[offset + 15];
            voice.operators[op].outputLevel = data[offset + 16];
            voice.operators[op].mode = data[offset + 17];
            voice.operators[op].coarse = data[offset + 18];
            voice.operators[op].fine = data[offset + 19];
            voice.operators[op].detune = data[offset + 20] - 7;
        }
        
        // Global parameters
        voice.algorithm = data[134];
        voice.feedback = data[135] & 0x07;
        // ... continue with remaining parameters
    }
};
```

---

## Pan Processing

```cpp
class PanProcessor {
public:
    void process(float& left, float& right, 
                 float inputA, float inputB,
                 const Performance& perf) {
        
        float panValue = calculatePan(perf);
        
        switch (perf.panMode) {
            case 0: // Combined Pan
                {
                    float combined = inputA + inputB;
                    left = combined * (1.0 - panValue);
                    right = combined * panValue;
                }
                break;
                
            case 1: // Both Level
                left = inputA * (1.0 - panValue);
                right = inputB * panValue;
                break;
                
            case 2: // A Level only
                left = inputA * (1.0 - panValue);
                right = inputB;
                break;
                
            case 3: // B Level only
                left = inputA;
                right = inputB * panValue;
                break;
        }
    }
    
private:
    float calculatePan(const Performance& perf) {
        float base = 0.5;
        float mod = 0;
        float range = perf.panRange / 99.0;
        
        switch (perf.panSelect) {
            case 0: // LFO
                mod = lfoValue * range;
                break;
            case 1: // Velocity
                mod = (lastVelocity / 127.0 - 0.5) * range;
                break;
            case 2: // Key Number
                mod = ((lastNote - 60) / 60.0) * range;
                break;
        }
        
        return clamp(base + mod, 0.0, 1.0);
    }
};
```

---

## VST3 Parameter Mapping

### Voice Parameters

| ID | Name | Min | Max | Default |
|----|------|-----|-----|---------|
| 0 | Algorithm | 1 | 32 | 1 |
| 1 | Feedback | 0 | 7 | 0 |
| 2-7 | OP1-6 Level | 0 | 99 | 0 |
| 8-13 | OP1-6 EG R1 | 0 | 99 | 99 |
| ... | ... | ... | ... | ... |

### Performance Parameters

| ID | Name | Min | Max | Default |
|----|------|-----|-----|---------|
| 1000 | Voice Mode | 0 | 2 | 0 |
| 1001 | Total Volume | 0 | 99 | 99 |
| 1002 | Balance | -50 | 50 | 0 |
| 1003 | Dual Detune | 0 | 7 | 0 |
| ... | ... | ... | ... | ... |

---

## File Format Support

### Supported Formats

| Extension | Description | Standard |
|-----------|-------------|----------|
| .syx | Standard SysEx dump | MIDI SysEx |
| .dx7 | DX7 voice bank | 32 voices, VMEM |
| .dx7ii | DX7II bank | V&P + ACED |

### Loading Priority

1. Try ACED format (DX7II specific)
2. Fall back to VCED (DX7 compatible)
3. Convert VMEM packed format if needed

---

## Testing Recommendations

### Voice Accuracy
1. Compare output against hardware recordings
2. Test all 32 algorithms
3. Verify feedback behavior
4. Check envelope timing

### Performance Accuracy
1. Verify Dual mode layering
2. Test Split point accuracy
3. Confirm Pan modes
4. Validate Controller responses

### SysEx Compatibility
1. Load factory ROM voices
2. Export and reimport
3. Test with hardware (if available)
4. Verify checksum calculation
