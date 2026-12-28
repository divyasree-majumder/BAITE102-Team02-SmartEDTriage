# Dynamic-Aging Triage Queue for Hospital Emergency Departments with Starvation-Free Guarantees

BAITE102 (Data Structures and Algorithms) project under Dr. Priya V. Covers M1, M3, and M4.

## Team-2
- Divyasree Majumder (26BIT0328)
- Swasti Jain (26BIT0367)

## Problem statement
Emergency departments order patients by acuity, so low-acuity cases can sit waiting indefinitely when urgent arrivals keep coming in. We are building an indexed priority queue in C that supports decrease-key when vitals worsen and uses a bounded aging rule so nobody waits past their triage level's limit. A discrete-event simulator on synthetic ED visits will compare time-to-doctor per triage level, max wait, throughput, and heap operation counts against static ESI ordering as arrival rates grow.

On top of the base rule, we are keeping a comfort bump for severe pain or vulnerable patients, a halfway nurse check-in timer alongside the max-wait timer, a 10-minute hold if someone steps out for the washroom so they don't lose their spot, and simple wait-time range updates.

## Folders
- `docs/` - diagram source files, PNGs, Review 1 PDF
- `papers/` - 5 papers each (2020 onwards, no repeats)
- `src/` - C code

## Build and run
```bash
gcc src/*.c -o triage_sim
./triage_sim
```
