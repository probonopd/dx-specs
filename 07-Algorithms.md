# DX7II Algorithms Reference

## Algorithm Diagrams

All 32 algorithms showing operator routing. 

**Legend:**
- Numbers 1-6 = Operators
- Arrows show modulation direction
- Boxed operators [n] = Carriers (audio output)
- FB = Feedback position

---

## Algorithms 1-8

### Algorithm 1
```
     6 (FB)
     │
     5
     │
  ┌──┴──┐
  ▼     ▼
  2     4
  │     │
  ▼     ▼
 [1]   [3]
```
Carriers: 1, 3

### Algorithm 2
```
  6
  │
  5
  │
  2 (FB)
  │
 [1]   4
       │
      [3]
```
Carriers: 1, 3

### Algorithm 3
```
     6 (FB)
     │
     5
     │
     4
     │
  ┌──┴──┐
  │  3  │
  │  │  │
  ▼  ▼  ▼
 [1]  2
     │
    [1]
```
Carriers: 1, 4

### Algorithm 4
```
  6 (FB)──┐
  │       │
  5       │
  │       │
  4───────┘
  │
 [3]   2
       │
      [1]
```
Carriers: 1, 3

### Algorithm 5
```
     6 (FB)
     │
     5
     │
  ┌──┴──┐
  ▼     ▼
  2     4
  │     │
  ▼     ▼
 [1]   [3]
```
Carriers: 1, 3

### Algorithm 6
```
     6 (FB)
     │
     5
     │
  ┌──┴──┐
  ▼     ▼
  2     4
  │     │
  ▼     ▼
 [1]   [3]
```
Carriers: 1, 3

### Algorithm 7
```
     6 (FB)
     │
  ┌──┴──┐
  5     │
  │     │
  2     4
  │     │
  ▼     ▼
 [1]   [3]
```
Carriers: 1, 3

### Algorithm 8
```
     6
     │
  ┌──┴──┐
  5     4 (FB)
  │     │
  2     │
  │     │
  ▼     ▼
 [1]   [3]
```
Carriers: 1, 3

---

## Algorithms 9-16

### Algorithm 9
```
  6
  │
  2 (FB)
  │
 [1]   5
       │
       4
       │
      [3]
```
Carriers: 1, 3

### Algorithm 10
```
       6 (FB)
       │
  3────┘
  │
 [4]   2
       │
      [1]    [5]
```
Carriers: 1, 4, 5

### Algorithm 11
```
     6 (FB)
     │
     3
     │
    [4]    2    [5]
           │
          [1]
```
Carriers: 1, 4, 5

### Algorithm 12
```
  6
  │
  2 (FB)
  │
 [1]  [3]  [4]  [5]
```
Carriers: 1, 3, 4, 5

### Algorithm 13
```
     6 (FB)
     │
  ┌──┴──┐
  5     3
  │     │
  ▼     ▼
 [4]   [2]   [1]
```
Carriers: 1, 2, 4

### Algorithm 14
```
     6 (FB)
     │
     5
     │
  ┌──┴──┐
  3     │
  │     │
  ▼     ▼
 [2]   [4]   [1]
```
Carriers: 1, 2, 4

### Algorithm 15
```
     6 (FB)
     │
  ┌──┴──┐
  5     │
  │     3
  │     │
  ▼     ▼
 [4]   [2]   [1]
```
Carriers: 1, 2, 4

### Algorithm 16
```
     6 (FB)
     │
     5
     │
  ┌──┴──┬──┐
  ▼     ▼  ▼
 [1]   [2] [3]   [4]
```
Carriers: 1, 2, 3, 4

---

## Algorithms 17-24

### Algorithm 17
```
  6
  │
  5
  │
  2 (FB)
  │
 [1]   [3]   [4]
```
Carriers: 1, 3, 4

### Algorithm 18
```
       6 (FB)
       │
  ┌────┼────┐
  ▼    ▼    ▼
 [1]  [2]  [3]   5
                 │
                [4]
```
Carriers: 1, 2, 3, 4

### Algorithm 19
```
     6 (FB)
     │
  ┌──┴──┬──┐
  ▼     ▼  ▼
  5    [4] [3]
  │
 [2]   [1]
```
Carriers: 1, 2, 3, 4

### Algorithm 20
```
       6 (FB)
       │
  ┌────┼────┐
  ▼    ▼    ▼
 [1]  [2]   3
            │
       ┌────┼────┐
       ▼    ▼    ▼
      [4]  [5]  ... 
```
Carriers: 1, 2, 4, 5

### Algorithm 21
```
       6 (FB)
       │
  ┌────┼────┬────┐
  ▼    ▼    ▼    ▼
 [1]  [2]  [3]   5
                 │
                [4]
```
Carriers: 1, 2, 3, 4

### Algorithm 22
```
     6 (FB)
     │
  ┌──┴──┬──┬──┐
  ▼     ▼  ▼  ▼
 [1]   [2][3][4]  [5]
```
Carriers: 1, 2, 3, 4, 5

### Algorithm 23
```
       6 (FB)
       │
  ┌────┼────┬────┐
  ▼    ▼    ▼    ▼
 [1]  [2]  [3]  [4]   [5]
```
Carriers: 1, 2, 3, 4, 5

### Algorithm 24
```
       6 (FB)
       │
  ┌────┼────┬────┬────┐
  ▼    ▼    ▼    ▼    ▼
 [1]  [2]  [3]  [4]  [5]
```
Carriers: 1, 2, 3, 4, 5

---

## Algorithms 25-32

### Algorithm 25
```
       6 (FB)
       │
  ┌────┼────┬────┬────┐
  ▼    ▼    ▼    ▼    ▼
 [1]  [2]  [3]  [4]  [5]
```
Carriers: 1, 2, 3, 4, 5

### Algorithm 26
```
       6 (FB)
       │
  ┌────┴────┐
  ▼         ▼
  5        [3]
  │
 [4]   [1]  [2]
```
Carriers: 1, 2, 3, 4

### Algorithm 27
```
  6
  │
  5 (FB)
  │
 [4]   [1]  [2]  [3]
```
Carriers: 1, 2, 3, 4

### Algorithm 28
```
     6 (FB)
     │
     5
     │
    [4]   3
          │
         [2]   [1]
```
Carriers: 1, 2, 4

### Algorithm 29
```
     6 (FB)
     │
    [5]   [1]  [2]  [3]  [4]
```
Carriers: 1, 2, 3, 4, 5

### Algorithm 30
```
     6 (FB)
     │
     5
     │
    [4]   [1]  [2]  [3]
```
Carriers: 1, 2, 3, 4

### Algorithm 31
```
     6 (FB)
     │
    [5]   [1]  [2]  [3]  [4]
```
Carriers: 1, 2, 3, 4, 5

### Algorithm 32
```
[1]  [2]  [3]  [4]  [5]  [6] (FB)

All carriers, no modulators (except FB)
```
Carriers: 1, 2, 3, 4, 5, 6

---

## Algorithm Summary Table

| Algo | Carriers | Modulator Chains | FB Op | Character |
|------|----------|------------------|-------|-----------|
| 1 | 1, 3 | 6→5→2→1, 5→4→3 | 6 | Paired stacks |
| 2 | 1, 3 | 6→5→2→1, 4→3 | 2 | E-piano type |
| 3 | 1, 4 | 6→5→4, 3→1, 2→1 | 6 | Brass type |
| 4 | 1, 3 | 6→5→4→3, 2→1 | 6 | Brass type |
| 5 | 1, 3 | 6→5→2→1, 5→4→3 | 6 | Dual |
| 6 | 1, 3 | 6→5→2→1, 5→4→3 | 6 | Dual |
| 7 | 1, 3 | 6→5→2→1, 6→4→3 | 6 | Linked |
| 8 | 1, 3 | 6→5→2→1, 4→3 | 4 | Piano type |
| 9 | 1, 3 | 2→1, 6→5→4→3 | 2 | Combo |
| 10 | 1, 4, 5 | 6→3→4, 2→1 | 6 | 3 carriers |
| 11 | 1, 4, 5 | 6→3→4, 2→1 | 6 | 3 carriers |
| 12 | 1, 3, 4, 5 | 2→1 | 2 | 4 carriers |
| 13 | 1, 2, 4 | 6→5→4, 3→2 | 6 | 3 carriers |
| 14 | 1, 2, 4 | 6→5→4, 5→3→2 | 6 | Complex |
| 15 | 1, 2, 4 | 6→5→4, 3→2 | 6 | 3 carriers |
| 16 | 1, 2, 3, 4 | 6→5→(1,2,3) | 6 | Organ type |
| 17 | 1, 3, 4 | 6→5→2→1 | 2 | 3 carriers |
| 18 | 1, 2, 3, 4 | 6→(1,2,3), 5→4 | 6 | Organ type |
| 19 | 1, 2, 3, 4 | 6→5→2, 6→4, 6→3 | 6 | Organ type |
| 20 | 1, 2, 4, 5 | 6→3→(4,5), 6→(1,2) | 6 | Complex |
| 21 | 1, 2, 3, 4 | 6→(1,2,3), 5→4 | 6 | 4 carriers |
| 22 | 1, 2, 3, 4, 5 | 6→(1,2,3,4) | 6 | 5 carriers |
| 23 | 1, 2, 3, 4, 5 | 6→(1,2,3,4) | 6 | 5 carriers |
| 24 | 1, 2, 3, 4, 5 | 6→(1,2,3,4,5) | 6 | 5 carriers |
| 25 | 1, 2, 3, 4, 5 | 6→(1,2,3,4,5) | 6 | 5 carriers |
| 26 | 1, 2, 3, 4 | 6→5→4, 6→3 | 6 | 4 carriers |
| 27 | 1, 2, 3, 4 | 6→5→4 | 5 | 4 carriers |
| 28 | 1, 2, 4 | 6→5→4, 3→2 | 6 | 3 carriers |
| 29 | 1, 2, 3, 4, 5 | 6→5 | 6 | 5 carriers |
| 30 | 1, 2, 3, 4 | 6→5→4 | 6 | 4 carriers |
| 31 | 1, 2, 3, 4, 5 | 6→5 | 6 | 5 carriers |
| 32 | 1, 2, 3, 4, 5, 6 | None | 6 | All carriers |

---

## Implementation Notes

### Feedback Operator Locations

| Algorithms | Feedback Operator |
|------------|-------------------|
| 1, 3, 4, 5, 6, 7, 10, 11, 13, 14, 15, 16, 18, 19, 20, 21, 22, 23, 24, 25, 26, 28, 29, 30, 31, 32 | 6 |
| 2, 9, 12, 17 | 2 |
| 8 | 4 |
| 27 | 5 |

### Carrier Count Distribution

| # Carriers | Algorithms |
|------------|------------|
| 2 | 1, 2, 3, 4, 5, 6, 7, 8, 9 |
| 3 | 10, 11, 13, 14, 15, 28 |
| 4 | 12, 16, 17, 18, 19, 20, 21, 26, 27, 30 |
| 5 | 22, 23, 24, 25, 29, 31 |
| 6 | 32 |

### Sound Character by Algorithm

| Type | Algorithms | Description |
|------|------------|-------------|
| E-Piano | 1, 2, 5, 8 | Deep stacks, bell-like |
| Brass | 3, 4 | Bright, harmonically rich |
| Organ | 16, 18, 19 | Multiple sine carriers |
| Strings | 22, 23 | Multiple detuned carriers |
| Bells | 10, 11 | Three carrier metal |
| Additive | 32 | Pure additive synthesis |
