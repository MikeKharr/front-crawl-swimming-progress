# Reading Apple Watch swim data

The watch data drove most of the decisions in this repo, and one misreading of it sent the analysis the wrong way for a day. This page records what each number means as I currently understand it.

## The Auto Sets screen

Each row shows a set the watch detected between rests.

| Field | Meaning |
|---|---|
| Distance | Metres in the set |
| Pace, first part (2'14'') | Time per 100 m, 50 m or 25 m, depending on the tab selected at the top |
| Pace, second part (/40) | **Strokes per the same distance as the tab.** On the /100 M tab, 40 means 40 strokes per 100 m |
| Swim | Swimming time for the set |
| Rest | Rest after the set |
| Avg. SWOLF | An efficiency score per length: seconds plus strokes. Lower is better. Useful for comparing your own sets, not for comparing people |

## The trap: one arm or two?

The watch counts the strokes of the arm wearing it. This is my understanding, and a hand count of one length is still an open item to confirm it.

- 38–40 per 100 m on the watch ≈ 10 per 25 m on one arm ≈ **19–20 strokes per 25 m with both arms**.
- Read wrongly as 38–40 strokes per 25 m, it looks like a very short, slipping stroke. That was the first diagnosis, and it was wrong. See [decisions](../DECISIONS.md).

## Getting stroke rate from the numbers

```
strokes per minute (both arms) = (watch strokes per 100 m × 2) ÷ (seconds per 100 m) × 60
```

| Pace per 100 m | Watch strokes per 100 m | Stroke rate, both arms |
|---|---|---|
| 2'22 | 41 | about 35 per minute |
| 2'14 | 40 | about 36 |
| 2'00 | 40 | about 40 |
| 1'40 | 40 | about 48 |

My stroke count barely moves between 1'38 and 2'23 pace. All the speed comes from stroke rate. As a coaching rule of thumb, fitness swimmers are usually at 50–60 strokes a minute.

## Other fields

- **Avg. Pace on the summary** includes rest time, so it is slower than your swimming pace.
- **Heart rate** from the wrist is unreliable in water. Use it as a rough guide only.
- **Kilocalories** are estimates.

Examples with screenshots: [2026-12-04](../log/2026-12-04-steady-2500m.md), [2026-12-05](../log/2026-12-05-goal-pace-2200m.md)
