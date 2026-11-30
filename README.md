# SteadyHead VR

Phone-VR head-tracking study for Procus-style smartphone headsets. Everything is in one file, `index.html` (plain WebGL + JavaScript, no libraries, no build step).

Three orientation estimators run in parallel on the same IMU samples. Only the selected one drives the camera:

| Mode | What it is |
|---|---|
| `GYRO` | Gyroscope integration only (quaternion exp-map), with gyro bias calibration |
| `COMP` | Quaternion complementary filter: gyro prediction + accelerometer tilt correction (α, with accel gating) |
| `FUSED` | Android's built-in gyro+accel fusion (`RelativeOrientationSensor`, fallback `deviceorientation`) |

## Requirements
- Android phone with Chrome, gyroscope and accelerometer
- Procus (or any Cardboard-style) headset
- A PC only for uploading the file to GitHub

## 1. Host it over HTTPS (motion sensors only work on https:// or localhost)
1. On github.com, create a public repository, e.g. `steadyhead-vr`.
2. Upload `index.html` (and this README) to the repository root.
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. After 1–2 minutes the app is at `https://<your-username>.github.io/steadyhead-vr/`.
5. Open that link in Chrome on the phone. The status line should say **Secure context ✓** and **Gyroscope API ✓**.

## 2. Phone setup
- Turn off auto-brightness and set brightness to maximum. Turn on Do Not Disturb.
- In the menu, set the **Phone screen width in landscape** parameter (Oppo F21 Pro: 148.9 mm; change it for other phones).
- Enter VR, insert the phone into the headset, and keep the headset still for about 2 s. A beep confirms the gyro-bias calibration.
- Tapping the screen (if reachable) recenters the view. The small ✕ at the top centre exits.

## 3. Sessions (menu → Session type)
| Session | Procedure | Output |
|---|---|---|
| **Stereo alignment** | Look at − / + and hold to change the image separation until the yellow cross fuses into a single relaxed image. Then look at SAVE. | `lensSepMm` setting |
| **Static drift test** | Rest the headset on a table and don't touch it for 120 s. | drift slope (°/min) and jitter (°) per estimator, per axis |
| **Return-to-start test** | Hold the headset against a mark on the table. After the long beep, rotate it freely for 30 s. After the double beep, put it back on the mark and hold for 10 s. | return error (°) per estimator |
| **Fitts study** | Participant ID `P1`, `P2`, … sets the mode order (cyclic Latin square). The participant does 3 blocks, one per mode, with labels hidden. Each block is 1 practice ring plus 4 rings (A = 20°/40° × W = 3°/6°) of 9 targets, selected by dwell, then 2 in-VR questions. Takes about 6–8 min. | trials, questionnaire, frame-rate and latency stats |
| **Free explore / demo** | Look down to switch GYRO / COMP / FUSED live. Use this for the demo video. | – |

## 4. Getting the data
Menu → **Share CSVs** (WhatsApp/Drive/email) or **Download CSVs**. Files:

| File | Contents |
|---|---|
| `steadyhead_sessions.csv` | one row per session: settings, sensor sources, gyro bias, measured IMU rate |
| `steadyhead_trials.csv` | one row per target selection: A, W, ID, pointing time, re-entries, dwell jitter, endpoint error, timeout |
| `steadyhead_questions.csv` | stability (1–7) and discomfort (0–3) per block |
| `steadyhead_blocks.csv` | per block: mean fps, 5th-percentile fps, IMU sample age at render, IMU/fused rates, % accel samples accepted |
| `steadyhead_tests.csv` | static drift and return-to-start results per estimator |
| `steadyhead_drift.csv` | 20 Hz yaw/pitch/roll time series of all three estimators during the tests |
| `steadyhead_motion.csv` | 10 Hz head yaw/pitch/roll during Fitts rings |
| `steadyhead_summary.txt` | the summary table shown in the menu |

Analysis notes: the first selection of every ring and the practice rings are flagged (`measured = 0` / `practice = 1`). ID = log2(A_actual/W + 1). Pointing time = start of the successful dwell − trial start. Throughput = mean ID / mean pointing time per condition.

Data is stored in the phone's browser storage until you press **Clear all data**.

## 5. PC preview (no headset)
Open `index.html` in desktop Chrome. With no motion sensors, the app falls back to mouse look: drag to look, **R** recenter, **M** mono/stereo, **1/2/3** switch mode in explore, **Esc** exit. Mono view is useful for clean screenshots.

## Troubleshooting
| Symptom | Fix |
|---|---|
| "Not a secure context" | Open the https:// GitHub Pages link, not a file or http:// link |
| View doesn't move / mouse mode on phone | Chrome → Site settings → Motion sensors → Allow; reload |
| Double image | Run **Stereo alignment** and adjust the lens separation |
| "Calibrating" never finishes | Put the headset on a table; the stillness threshold is 3°/s |
| FUSED block skipped | The phone exposes no fused orientation sensor; GYRO and COMP still work |
| Screen dims or locks | Screen wake lock failed; raise the screen timeout in Android settings |
