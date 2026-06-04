# Goose Decode Lab — Community Contribution Guide

> **Goal**: Collectively decode bytes 20–91 of the WHOOP 5.0 96-byte BLE packet.
> Every confirmed byte mapping improves analytics accuracy for all Goose users.

---

## How to Contribute a Capture

### Step 1 — Record a session in Goose

1. Open Goose → More → Developer Tools → **Decode Lab**
2. Tap **Start Session**
3. Perform activities from the tag list below — tap the tag button at the start of each activity
4. Tap **End Session** when done
5. Tap **Export** → share the `.goose-capture` file

### Step 2 — Submit

Open an issue in this repo titled:
```
[capture] <firmware_version> — <activity_tags_used>
```

Attach the `.goose-capture` file. Example: `[capture] 5.0.1 — Running_Easy, Resting_Supine, Breath_Hold`

---

## Activity Tags

Use these exact tag names in your session. Mixing controlled activities gives the correlator the most signal:

| Tag | Description |
|-----|-------------|
| `Resting_Supine` | Lying flat, still, relaxed for 3+ min |
| `Resting_Seated` | Seated, no movement, relaxed for 3+ min |
| `Walking_Slow` | Slow walk ~2 km/h |
| `Walking_Fast` | Brisk walk ~5 km/h |
| `Running_Easy` | Easy jog ~7–9 km/h |
| `Running_Hard` | Hard effort run >12 km/h |
| `Cycling` | Stationary or road cycling |
| `Breathing_Slow` | Deliberate slow breathing, 4s inhale / 4s exhale |
| `Breathing_Fast` | ~20 breaths/min deliberately |
| `Breath_Hold` | Full inhale, hold for 10–20s |
| `Sleep_Still` | Worn during actual sleep (overnight export) |
| `Cold_Water` | Cold shower or cold water exposure |
| `Hot_Environment` | Sauna or hot environment for 5+ min |
| `Known_HRV_High` | Capture shortly after a known high-HRV morning |
| `Known_HRV_Low` | Capture during known high-stress / low-HRV period |

---

## `.goose-capture` Format

```json
{
  "schema_version": 1,
  "session_id": "<uuid>",
  "firmware_version": "5.0.1",
  "device_id_hash": "<sha256 of device serial — anonymised>",
  "recorded_at_iso": "2026-06-04T10:00:00Z",
  "duration_seconds": 1800,
  "activity_tags": [
    { "tag": "Resting_Supine", "start_ms": 0, "end_ms": 180000 },
    { "tag": "Walking_Fast",   "start_ms": 180000, "end_ms": 360000 }
  ],
  "packets": [
    {
      "timestamp_ms": 1000,
      "bytes_hex": "00112233...ff"
    }
  ],
  "known_signals_summary": {
    "hr_bpm_range": [52, 145],
    "rr_ms_range": [410, 1150],
    "spo2_pct_range": [96, 99],
    "skin_temp_c_range": [33.1, 35.8]
  }
}
```

**Privacy**: The `device_id_hash` field is a one-way hash of your device serial. It is never reversible to your identity. Raw packet bytes contain no biometric identifiers beyond what is listed in `known_signals_summary`.

---

## What Happens With Your Submission

1. A maintainer runs the Rust correlator (`goose decode-lab correlate`) on the batch
2. Candidate byte hypotheses are posted in a pinned **Byte Hypothesis** issue
3. When 3+ independent captures from different users confirm a hypothesis, it is promoted to `confirmed` and merged into `docs/firmware-compat.json` in the main Goose repo

---

## Current Hypothesis Status

See the pinned **[Byte Hypothesis Tracker]** issue for the live decoding progress table.

| Byte Range | Current Hypothesis | Confidence | Confirmed By |
|------------|-------------------|------------|-------------|
| 7–9 | Accelerometer X/Y/Z | Candidate | 0 submissions |
| 10–12 | Gyroscope X/Y/Z | Candidate | 0 submissions |
| 13 | Motion intensity scalar | Candidate | 0 submissions |
| 14–15 | PPG amplitude | Candidate | 0 submissions |
| 20–91 | Unknown | Undecoded | — |

---

## Maintainer Responsibilities

- Triage new capture submissions within 7 days
- Run correlator monthly or when 5+ new captures accumulate
- Keep Byte Hypothesis Tracker issue updated
- Publish decoding progress in CHANGELOG.md

**Current maintainer**: @ipratikmenon

---

## Getting Started as a Maintainer

```bash
git clone https://github.com/ipratikmenon/goose-captures.git
cd goose-captures

# Run the correlator on all submitted captures
cargo run --manifest-path ../GooseClone/goose/Rust/core/Cargo.toml \
  --bin decode_correlator -- captures/

# Output: hypothesis_report.json
```
