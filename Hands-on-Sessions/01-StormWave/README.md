# StormWave hands-on workshop: three-radio spectrum view and two-radio data experiment

This workshop starts in the StormWave graphical application. Participants then keep its **Spectrum Monitor** running on one reserved USRP while a separate terminal script uses **two other USRPs** to transmit, receive, and save measurements. Allow approximately 25–35 minutes for the guided activities, plus time for hardware setup.

> **Scope:** The terminal script generates its own repeated BPSK or QPSK bursts with equal-length quiet periods. It does **not** transmit StormWave's HORNet, OFDM, or other GUI waveforms. The StormWave GUI monitor is a live visual aid; the script's separate receiver supplies the IQ, spectrum bands, and SNR estimate in the CSV.

## Contents

| File | Purpose |
| --- | --- |
| `README.md` | Complete setup, presenter sequence, measurements, and troubleshooting. |
| `QUICK_START.md` | Participant checklist for the bench. |
| `stormwave_rf_experiment.py` | Interactive GNU Radio/UHD transmitter, receiver, and logger. |
| `COPY_SCRIPT.md` | Entire `.py` source in a Python code block with a copy control in Markdown viewers. |
| `.gitignore` | Keeps large IQ recordings and run output out of Git. |

## 1. Plan the three radios

All three radios must be visible **from the same host/container** to both the GUI and the terminal. Write down their UHD address, physical label, and connection before starting:

| Role | UHD address example | Hardware connection | Software |
| --- | --- | --- | --- |
| M: live monitor | `serial=<MONITOR_SERIAL>` or `addr=<MONITOR_IP>` | Monitor antenna, or a properly attenuated/isolated RF splitter output | StormWave GUI only |
| T: transmitter | `serial=315F2A8` (example) | TX antenna on selected `TX/RX` port, or an attenuated RF cable | Terminal script only |
| R: experiment receiver | `serial=315F2FB` (example) | RX antenna or attenuated RF cable on the RX port chosen in the script | Terminal script only |

The actual selection numbers and devices vary by testbed. A B210 typically appears in discovery as `type: b200`; an N210 appears as `type: usrp2`. The script identifies B210 by serial and N210 by IP. **Never assign M to T or R.** The script can reserve M and remove it from the TX/RX menus. If only two radios are available, skip the simultaneous GUI monitor and use both for the experiment; stop the GUI monitor before opening those radios in the script.

**RF setup:** Use only your site's permitted frequency and approved antenna/cable setup. Do not directly connect a transmitter port to a receiver port with an unattenuated cable. If you use a cable solely between T and R, the third monitor needs an antenna or a suitably isolated/attenuated splitter path to see the signal. A monitor receiving only ambient noise does not invalidate the separate script's capture.

### Hardware and storage check

Run in a terminal **before** starting the GUI monitor:

```bash
uhd_find_devices
uhd_usrp_probe --args="serial=<REPLACE_WITH_B210_SERIAL>"
df -h .
python3 -c 'import numpy; from gnuradio import gr, blocks, uhd; print("Dependencies OK")'
```

For an N210, use `--args="addr=<IP>"` instead. Confirm three unique devices, two working antenna paths, and free disk space. Complex64 IQ uses about **480 MB per minute at 1 MS/s** or **960 MB per minute at 2 MS/s**, plus a small CSV. Prefer a known persistent experiment workspace if the container's Desktop is temporary. USB 3 is preferable for B210 streaming; check UHD's reported USB mode. The container must have GNU Radio, UHD utilities, NumPy, and network/USB access to the devices.

## 2. Presenter introduction: StormWave GUI (about 5 minutes)

1. Open a terminal in the StormWave graphical desktop and launch the application from its own directory:

   ```bash
   cd /opt/stormwave
   python3 run_gui.py
   ```

   The GUI requires a desktop display (the noVNC graphical session is suitable). If the GUI is already running, use it instead of launching another copy.

2. Show **Configuration and Visualization**: discover/select a USRP, choose a built-in waveform, see parameters generated from JSON, and explain Start/Pause. For this combined experiment, **do not press the GUI's waveform Start button**: the terminal will use T and R. If you demonstrate a GUI waveform first, stop it and release its radio before continuing.
3. Show **Waveform Tools**: the compatibility checker checks a custom Python file's existence and the basic JSON structure; **Generate Sample Files** produces starter Python/JSON files. A passed check does not prove RF transmission.
4. Show **Terminal Log + UPS Power** and **Data Collection**. The GUI's own data collection records configuration/GPS fields; it does not produce the received IQ/SNR measurements used in this workshop. Those come from the terminal script.
5. Explain the three roles: M shows a live spectrum, T sends repeated BPSK/QPSK bursts, and R collects IQ and measurements.

## 3. Reserve and start the GUI monitor (about 3 minutes)

1. In **Configuration and Visualization**, leave the GUI waveform **stopped**. Click **Reinitialize Monitor USRP**. In the dialog, select the radio assigned to **M** and confirm its serial/IP in the message and monitor label. Do not select T or R.
2. Click **Monitor OFF** to turn it on. The button should say **Monitor ON** and the spectrum panel should appear. The initial monitor frequency is **2.45 GHz**.
3. In the monitor panel, set **Frequency (Hz)** to `2.465e9`, then finish editing. The current GUI code does **not** retune an already running monitor just because this text changes. Click **Monitor ON** to turn it off, then **Monitor OFF** to turn it back on. The panel is now initialized at 2.465 GHz. Verify the panel identifies radio M.
4. The GUI monitor's sample rate is **500 kS/s**, displaying approximately **±250 kHz** around its center. It is a live view of only part of the experiment receiver's 1 or 2 MS/s sampled spectrum. Do not treat its display as calibrated received power or as the stored CSV spectrum.

If M is unavailable, stop this monitor before using that radio elsewhere. A GUI process and terminal script should not try to stream from the same radio simultaneously.

## 4. Run the terminal experiment (about 10 minutes)

Open **another terminal** in the same desktop/container; keep the GUI monitor open. Put `stormwave_rf_experiment.py` somewhere accessible, then:

```bash
cd /path/to/this/workshop
python3 stormwave_rf_experiment.py
```

Answer the prompts in this order:

1. At **Reserve one radio for the StormWave GUI monitor?**, enter `y`. Select M; it is excluded from the following menus. If only two radios were discovered, the reservation prompt does not appear: the GUI monitor must be off.
2. Select T as **TRANSMITTER**, then R as **RECEIVER**. Verify the printed serial or IP, not just menu number. The same radio cannot be chosen for both.
3. Choose **Receiver RF input**: `RX2` or `TX/RX`, matching the *physical connector* carrying the RX antenna or attenuated cable. The transmitter uses `TX/RX`. The script prints UHD's selected frontend and antenna when it starts. If the hardware is on RF B but UHD has selected RF A, change the physical connection or verify the channel mapping before relying on the result.
4. Enter a **new output folder**, for example `./workshop_run_01`. Use a new folder when changing script versions; the script checks the CSV header and rejects a folder with an incompatible older format.
5. Choose **BPSK** or **QPSK**, frequency **2.460 / 2.465 / 2.470 GHz**, TX gain **6.5 / 10 / 15 dB**, and sample rate **1 / 2 MS/s**. Start with BPSK, **2.465 GHz**, **10 dB**, **1 MS/s**. The script uses a fixed **20 dB RX gain**.
6. Enter duration in **minutes**. `0.5` is 30 seconds; `1` is one minute. Review the disk estimate, then enter `y` at the transmission confirmation.
7. Watch the GUI monitor and terminal together. The terminal reports one window about every second. Each complete window is appended to the CSV immediately. The requested duration controls transmission time; an extra partial RX window can appear because RX starts about 0.3 seconds before TX.
8. At **Run another configuration?**, enter `y` to append another run to the same CSV, or `n` to stop. Keep T, R, M, receiver input, RX gain, and sample rate fixed when comparing TX gain or modulation.

If `SNR=None`, the burst/quiet contrast did not reach the script's **3 dB** reporting threshold in that window. It is not a software crash or a zero-BER result. First check M/T/R selection, frequency, correct RF A/B side, TX `TX/RX` port, the chosen RX port, and the attenuated/antenna RF path. A single nonempty SNR surrounded by empty values is not a stable link. GNU Radio buffer warnings can occur without stopping the capture; verify whether rows continue and inspect the IQ file/stream health.

## 5. Inspect what was saved (about 5 minutes)

The chosen output directory contains:

- **`experiment_data.csv`:** one CSV for every run in that output directory, with approximately one row per second; each run has its own `run_id`.
- **`<run_id>_<modulation>_rx_iq.cf32`:** separate continuous raw receiver samples. Each complex sample is interleaved, little-endian float32 **I, Q** (8 bytes per complex sample). At 1 MS/s, the file grows approximately 8 MB/s.

The raw IQ is kept outside the CSV to avoid millions of numeric columns. These fields describe a CSV row:

| Column | Meaning |
| --- | --- |
| `run_id`, `window_start_utc`, `window_end_utc`, `window_seconds` | Run and measurement interval. UTC timestamps. |
| `waveform_type`, `modulation`, `monitor_device`, `tx_device`, `rx_device`, `tx_antenna`, `rx_antenna` | Labels and three radio roles. `waveform_type` is **Burst PSK**; it is not HORNet. |
| `frequency_hz`, `tx_gain_db`, `rx_gain_db`, `sample_rate_sps`, `duration_minutes` | Requested settings. `applied_*` columns record what UHD actually configured. |
| `burst_dbfs`, `noise_dbfs`, `burst_contrast_db` | Relative power during high/low 10 ms intervals, after per-interval DC mean removal. They are **not calibrated dBm**. |
| `snr_estimate_db` | Estimated `(burst power − quiet power) / quiet power` in dB, only reported if contrast is at least 3 dB. Blank means insufficient separation. It is **not decoded-symbol SNR**. |
| `dc_bin_dbfs`, `peak_outside_dc_dbfs` | Center FFT bin and highest bin more than 5 kHz away; a large center spike may reflect a receiver artifact or leakage. |
| `spectrum_band_00_dbfs` … `spectrum_band_63_dbfs` | Coarse 64-band spectrum per one-second window, in relative FFT dBFS. Frequency of band `i` is `spectrum_first_band_center_hz + i × spectrum_band_spacing_hz`. At 1 MS/s, spacing is 15,625 Hz. |
| `iq_file`, `iq_start_sample`, `iq_sample_count` | Which raw IQ file and sample range generated this row. |

This script does **not** decode packets, measure BER, report absolute received dBm, or establish that one modulation is inherently better. SNR depends on the RF path and background conditions. An initial center-frequency/DC transient and an incomplete final row can differ from the steady middle windows.

### Quick summary using only Python's standard library

Change `CSV_PATH` to the output folder you used:

```bash
CSV_PATH=./workshop_run_01/experiment_data.csv python3 - <<'PY'
import csv, os, statistics
from collections import defaultdict
runs = defaultdict(list)
with open(os.environ['CSV_PATH'], newline='') as file:
    for row in csv.DictReader(file):
        runs[row['run_id']].append(row)
for run_id, rows in runs.items():
    full = [r for r in rows if float(r['window_seconds']) >= 0.99]
    stable = full[1:] if len(full) > 1 else full  # omit first startup window
    snr = [float(r['snr_estimate_db']) for r in stable if r['snr_estimate_db']]
    print(run_id, rows[0]['modulation'], 'windows:', len(rows),
          'median SNR (dB):', round(statistics.median(snr), 2) if snr else 'no reliable estimate')
PY
```

## 6. Guided investigations (about 8 minutes)

Keep the same T/R radios, cables/antennas, frequency, RX gain, sample rate, and duration unless the named variable is changing.

| Activity | Runs | Explain to participants |
| --- | --- | --- |
| Gain comparison | BPSK at 2.465 GHz, 1 MS/s; repeat at 6.5, 10, and 15 dB TX gain | Compare median burst level and estimated SNR across run IDs; do not confuse gain settings with calibrated TX output power. |
| Modulation comparison | Same RF setup and gain; BPSK then QPSK for equal duration | Compare changes over time and spectrum bands. The code's BPSK/QPSK bursts have no demodulator, so this is not a BER comparison. |
| Frequency comparison | Keep modulation/gain; repeat at 2.460, 2.465, and 2.470 GHz | Retune the **GUI monitor** between runs using OFF then ON; compare CSV power/SNR and environmental variation. |
| Signal change event | Watch `noise_dbfs` and `snr_estimate_db` each second | Discuss what can cause a rise in noise or loss of burst separation, without assigning a cause from CSV alone. |

The live monitor shows the signal if its third RF path receives it. The CSV and IQ are always measured on **R**, not M; a spectrum difference between the GUI and CSV may result from different receivers, antennas, gains, and sample rates.

## 7. Close and retain the results

1. Enter `n` at the script's rerun prompt. If interrupted with `Ctrl+C`, the flowgraphs stop and already flushed CSV rows remain, although the last partial window may not be written.
2. In the GUI, turn the monitor **OFF**; close StormWave when finished.
3. Keep the CSV and IQ recordings in your experiment storage. Avoid adding raw `.cf32` files or participant data to the Git repository.
4. For reproducibility, note the actual radio serials/IPs, physical antenna/cable layout, date, script revision, and whether RF was over the air or attenuated cable.

## 8. Add the workshop files to an existing Git repository

Copy `README.md`, `QUICK_START.md`, `stormwave_rf_experiment.py`, `COPY_SCRIPT.md`, and `.gitignore` into your desired repo folder (for example, `workshops/stormwave/`). From the **repository root**:

```bash
git status
git add workshops/stormwave/README.md workshops/stormwave/QUICK_START.md workshops/stormwave/stormwave_rf_experiment.py workshops/stormwave/COPY_SCRIPT.md workshops/stormwave/.gitignore
git commit -m "Add StormWave three-radio workshop"
git push
```

Adjust the paths to the folder you chose. Open [`COPY_SCRIPT.md`](COPY_SCRIPT.md) for a fenced Python block that can be copied in one action, or open the actual `.py` file in your editor. Keep the `.py` as a real file for running; copying only a fragment from the middle of a function causes Python indentation errors.
