# Hands-on Session 1: StormWave waveform monitoring and RF data collection

In this assignment, we use **StormWave** in a UnionLabs container to transmit a waveform, observe it on a second USRP, and then collect a labeled RF dataset with a Python experiment. We finish by saving the results in the experiment workspace and downloading a copy for analysis.

The goal is to complete one workflow from **container access → live RF observation → repeatable capture → reusable data**. The StormWave introduction uses two N210s. During data collection, one of those N210s stays on as a live monitor; the Python script uses the other N210 and a third N210/B210 for TX and RX.

You will learn how to scale and open the StormWave container, run and monitor a GUI waveform, hand the transmitting radio to the Python script, choose experiment parameters and duration, inspect the IQ/CSV output, and download results for later analysis.

> **Presenter note:** The callouts below mark places to add screenshots. Verify the exact portal labels and radio assignments on the workshop account before presenting. The Python script transmits its **own Burst PSK** signal, not the GUI waveform from the introduction.

## Before you begin

You need a UnionLabs account with access to the StormWave container, **three distinct radios visible inside that container**, and an approved RF path. The first GUI demonstration needs two N210s. Never connect TX directly to RX with an unattenuated cable. Confirm the site's permitted frequency and the available disk space before transmission.

| Role | StormWave demo | Python collection |
| --- | --- | --- |
| **M: monitor N210** | StormWave spectrum monitor | Remains the GUI monitor |
| **T: transmitter N210** | StormWave waveform TX | Script transmitter after GUI TX stops |
| **R: receiver N210/B210** | Idle | Script receiver and dataset source |

Write down each IP/serial and its physical RF connector. N210s generally appear to UHD as `type=usrp2` and can be selected by `addr=...`; B210s appear as `type=b200` and can be selected by serial. Menu numbers may change between sessions.

This folder contains `stormwave_rf_experiment.py` (the runnable script), `COPY_SCRIPT.md` (the full source in one copyable block), `QUICK_START.md`, and `.gitignore`. Keep recordings in your assigned **persistent UnionLabs workspace**, not in this Git repository. In commands below, replace `<WORKSPACE_PATH>` with the **actual absolute path inside the container**. Raw IQ consumes about **480 MB/minute at 1 MS/s** or **960 MB/minute at 2 MS/s**.

## 1. Scale the StormWave container

1. Sign in to UnionLabs, find the assigned **StormWave** container/image in your testbed, and use the portal's scale/start control to request **one running instance**.
2. Wait for the instance to become ready, then open its graphical desktop through its **Connect/noVNC** entry. Open a terminal in that desktop.
3. Check which radios this same container can access:

   ```bash
   uhd_find_devices
   ```

4. Identify M, T, and R by IP or serial, and verify the approved antenna/cable connections. If only two radios appear, you can run the GUI introduction, but you cannot simultaneously keep a separate monitor on while the Python script uses two radios.

> **Screenshot to add:** StormWave container selection, scale/start control, ready state, and desktop connection.

## 2. Start StormWave and test two N210s

In the desktop terminal, launch StormWave:

```bash
cd /opt/stormwave
python3 run_gui.py
```

If the GUI is already running, use the existing window.

1. In **Configuration and Visualization**, select N210 **T** for GUI transmission. Verify its IP/serial in the GUI.
2. Select a built-in waveform and an allowed frequency and modest TX gain. The example frequency below is **2.465 GHz**, if permitted at your site. Show participants where the waveform settings are displayed.
3. Click **Reinitialize Monitor USRP** and choose the *other* N210, **M**. Verify the selected monitor's IP/serial. Click the button initially labeled **Monitor OFF** to start it.
4. Set the monitor's **Frequency (Hz)** to `2.465e9`. If you edited this while the monitor was running, toggle it **off and back on** to apply the new center frequency.
5. Start the GUI waveform transmission on **T**. Show the live spectrum on **M** and compare the display before and during transmission. Explain that the monitor is an independent RF receiver.

The GUI monitor runs at about **500 kS/s**, displaying roughly **±250 kHz** around its center. It is a live view, not a saved recording of the full-band receiver dataset. If the signal is absent, check the center frequency, selected radios, antenna input, and the RF path between T and M.

> **Screenshot to add:** Transmitter selection, monitor chooser, waveform settings, and live spectrum while GUI transmission runs.

### Optional short app tour

Show **Waveform Tools** (sample waveform/JSON creation and basic checks), **Terminal Log + UPS Power**, and **Data Collection**. The GUI's Data Collection tab does not make the raw receiver IQ and per-window SNR CSV produced by the Python experiment below.

## 3. Stop transmission; leave the monitor on

Stop the **StormWave GUI waveform transmission on T**. Confirm that its transmission is stopped and that the **spectrum monitor on M remains on**. Leave StormWave open. This releases T for the terminal script while M remains a visual reference. Do not assign T or R to the GUI monitor: the GUI and the script should not stream from the same radio at once.

> **Screenshot to add:** GUI waveform stopped while the monitor remains visible and running.

## 4. Load and run the Python script

Open a **second terminal in the same container**. Put `stormwave_rf_experiment.py` in the workspace by cloning this repository, downloading that file from GitHub, or copying its entire code block from `COPY_SCRIPT.md`. Keep the `.py` file intact; copying only part of a function can cause an indentation error.

```bash
cd <WORKSPACE_PATH>
python3 /path/to/01-StormWave/stormwave_rf_experiment.py
```

Replace both placeholder paths with your actual container paths. Check dependencies if the script cannot import a package:

```bash
python3 -c 'import numpy; from gnuradio import gr, blocks, uhd; print("Dependencies OK")'
```

Answer the interactive prompts:

1. Enter **`y`** for **Reserve one radio for the StormWave GUI monitor?** and select **M** by its IP/serial. M is removed from the later TX/RX choices.
2. Select **T** as **TRANSMITTER** and **R** as **RECEIVER**. Verify each address, not only its menu number.
3. Choose the receiver RF input, **`RX2`** or **`TX/RX`**, matching the physical connection. The script uses `TX/RX` on the transmitter. Check the printed UHD frontend and antenna at startup.
4. Set **Output folder** to a path in your persistent workspace, such as `<WORKSPACE_PATH>/stormwave_run_01`, replacing the placeholder with the real path.
5. Select the first-run values in the table and enter the duration in **minutes**. Check the disk estimate and enter **`y`** at **Start this RF transmission?**.

| Parameter | Suggested first run | Other options |
| --- | --- | --- |
| Modulation | BPSK | QPSK |
| Frequency | 2.465 GHz | 2.460, 2.470 GHz |
| TX gain | 10 dB | 6.5, 15 dB |
| Sample rate | 1 MS/s | 2 MS/s |
| Duration | 1 minute | Any value of at least 0.01 minute |

RX gain is fixed at **20 dB** in this script. The script sends repeated bursts separated by quiet intervals, captures IQ on R, and appends approximately one measurement row per second to a single CSV. At **Run another configuration?**, choose `y` to append another run with a new `run_id`, or `n` to finish. Change one experimental setting at a time for a useful comparison.

> **Screenshot to add:** Terminal monitor reservation, TX/RX selection, parameters, and the first measurement windows.

## 5. See the signal while data is collected

Keep StormWave's monitor and the terminal visible together. When the script begins transmission on T, M should show RF activity **if it has a usable path to the signal**. The terminal should print lines resembling `Window 1: SNR=... dB, burst=... dBFS`. Point out that **M supplies the live picture**, while **R supplies the saved dataset**. The monitor covers only a 500 kS/s slice, so a wider signal might not fit entirely in the plot.

If the script frequency changes on a later run, change the GUI monitor's frequency to match and toggle its monitor off/on to retune it. `SNR=None` means the script did not find at least **3 dB burst-to-quiet separation** in that window. Check the frequency, RF path, receiver antenna port, and radio roles. This estimate is based on received power; it is **not** decoded-symbol SNR or bit error rate.

> **Screenshot to add:** Live monitor spectrum beside the running terminal experiment.

## 6. Save, inspect, and download the data

After the timed run, the output folder in your workspace contains:

```text
stormwave_run_01/
├── experiment_data.csv
└── <run_id>_<modulation>_rx_iq.cf32
```

| Output | What it contains |
| --- | --- |
| `experiment_data.csv` | One combined time-series CSV for runs in this folder: settings, labels, radio IDs, time windows, estimated SNR, burst/noise power, 64 spectrum-band columns, and pointers into the IQ file. |
| `*.cf32` | Continuous raw IQ as little-endian float32 I/Q pairs, about 8 bytes per complex sample. It is separate because millions of IQ samples do not fit usefully in a CSV row. |

For each row, `iq_file`, `iq_start_sample`, and `iq_sample_count` identify the corresponding raw samples. `spectrum_band_00_dbfs` through `spectrum_band_63_dbfs` describe a coarse spectrum for that window. Relative `dBFS` values are **not calibrated dBm**. Blank `snr_estimate_db` means no reliable estimate was reported for that window.

Inspect the result (after replacing `<WORKSPACE_PATH>`):

```bash
head -n 3 <WORKSPACE_PATH>/stormwave_run_01/experiment_data.csv
ls -lh <WORKSPACE_PATH>/stormwave_run_01/
```

**Download demonstration:** In the UnionLabs workspace/file access interface, find `stormwave_run_01` and use the available download control to save `experiment_data.csv` to your laptop. If the deployment offers only SSH/SCP, use that testbed's documented SSH endpoint and file transfer instructions. Downloading IQ is optional because it can be hundreds of megabytes. Open the downloaded CSV in a spreadsheet or Python notebook and compare rows across runs.

The same workflow can be repeated on **other UnionLabs testbeds that expose compatible UHD radios and software**, with that testbed's permitted RF settings and workspace path. UnionLabs lets experimenters access the testbed, execute the experiment, retain output in a workspace, and analyze downloaded data in their preferred tools.

> **Screenshot to add:** Saved workspace folder, CSV preview, download action, and downloaded file opened locally.

### Follow-up comparison

Run BPSK again with **6.5 dB** and **15 dB** TX gain while keeping the radio roles, frequency, sample rate, RX port, and RF path fixed. Compare the middle full-second rows across `run_id` values. Ask participants whether burst level and estimated SNR change consistently. The dataset does not measure BER or calibrated transmitted power.

## Finish

Answer `n` when finished, turn off the GUI monitor, and leave the CSV/IQ in the persistent workspace. Your container's storage is temporary, download results if required **before** ending the instance.

