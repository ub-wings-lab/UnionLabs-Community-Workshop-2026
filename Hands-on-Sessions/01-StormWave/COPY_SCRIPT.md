# Copy the complete workshop Python script

The fenced block below is identical to [`stormwave_rf_experiment.py`](stormwave_rf_experiment.py). Use the code-block copy control in a Markdown viewer, paste into a file named `stormwave_rf_experiment.py`, and run it with `python3`. When editing the script, regenerate this page from the real `.py` file so the two stay in sync.

```python
#!/usr/bin/env python3
"""Two-USRP StormWave workshop experiment (Python 3, GNU Radio, UHD, NumPy).

Run from a terminal with access to TWO different N210/B210 radios:
    python3 stormwave_rf_experiment.py

Continuously saves received complex64 IQ and writes one measurement row per
second to experiment_data.csv for the duration selected in minutes. Each row
includes settings, an on/off SNR estimate, and 64 averaged spectrum bands.
The SNR estimate is not decoded-symbol SNR or BER.
"""

import csv
import math
import os
import re
import subprocess
import time
from datetime import datetime, timedelta, timezone
from pathlib import Path

import numpy as np


FREQUENCIES_GHZ = (2.460, 2.465, 2.470)
TX_GAINS_DB = (6.5, 10.0, 15.0)
SAMPLE_RATES_MSPS = (1.0, 2.0)
MODULATIONS = ("BPSK", "QPSK")
RX_GAIN_DB = 20.0
TX_DELAY_SECONDS = 0.3
BURST_SECONDS = 0.1
SAMPLES_PER_SYMBOL = 8
SPECTRUM_BANDS = 64
WINDOW_SECONDS = 1.0


def discover_devices():
    """Parse UHD's discovery utility; show only radios with usable addresses."""
    try:
        completed = subprocess.run(
            ["uhd_find_devices"], text=True, capture_output=True, timeout=25,
            check=False,
        )
    except (FileNotFoundError, subprocess.TimeoutExpired) as exc:
        raise RuntimeError("Cannot run uhd_find_devices: " + str(exc)) from exc
    if completed.returncode:
        raise RuntimeError("uhd_find_devices failed:\n" +
                           (completed.stderr or completed.stdout).strip())
    devices = []
    for chunk in re.split(r"(?=-- UHD Device \d+)", completed.stdout):
        if not re.match(r"-- UHD Device \d+", chunk):
            continue
        # Match one line at a time. \s can cross newlines and UHD often emits
        # an empty `name:` field immediately before `type:`.
        fields = dict((key.lower(), val.strip()) for key, val in
                      re.findall(r"^[ \t]*(serial|addr|type|name):[ \t]*([^\r\n]*)",
                                 chunk, flags=re.MULTILINE | re.IGNORECASE))
        kind = fields.get("type", "").lower()
        if kind not in {"b200", "usrp2"}:
            continue
        # UHD B210 is reported as type=b200; use serial for unambiguous selection.
        address = ("serial=" + fields["serial"] if kind == "b200" and fields.get("serial")
                   else "addr=" + fields["addr"] if kind == "usrp2" and fields.get("addr")
                   else None)
        if address:
            devices.append({"type": kind, "serial": fields.get("serial", ""),
                            "ip": fields.get("addr", ""), "args": address,
                            "name": fields.get("name", "")})
    # UHD may report the same device on multiple interfaces.
    return list({d["args"]: d for d in devices}.values())


def choose(label, choices, display=str):
    while True:
        print("\n" + label)
        for i, choice in enumerate(choices, 1):
            print(f"  {i}. {display(choice)}")
        answer = input("Choose number: ").strip()
        if answer.isdigit() and 1 <= int(answer) <= len(choices):
            return choices[int(answer) - 1]
        print("Enter one of the displayed numbers.")


def tx_burst(modulation, sample_rate):
    """Known, reproducible burst interleaved with equal-length silence."""
    rng = np.random.default_rng(2026)
    count = max(1, round(sample_rate * BURST_SECONDS / SAMPLES_PER_SYMBOL))
    if modulation == "BPSK":
        symbols = (2 * rng.integers(0, 2, count, dtype=np.int8) - 1).astype(np.complex64)
    else:
        bits = rng.integers(0, 2, (count, 2), dtype=np.int8)
        symbols = ((2 * bits[:, 0] - 1) + 1j * (2 * bits[:, 1] - 1)).astype(np.complex64)
        symbols /= np.float32(np.sqrt(2.0))
    signal = (0.3 * np.repeat(symbols, SAMPLES_PER_SYMBOL)).astype(np.complex64)
    return np.concatenate((signal, np.zeros_like(signal)))


def measure(iq, sample_rate):
    """Estimate noise from quiet windows and total power from burst windows.

    dBFS here is relative to full-scale complex sample amplitude = 1. The
    detector requires a clear burst/noise separation; otherwise SNR is null.
    """
    window = max(1, round(sample_rate * 0.01))
    windows = len(iq) // window
    if windows < 30:
        raise ValueError("Too few IQ samples for burst analysis")
    x = iq[:windows * window].reshape(windows, window)
    # Remove per-window receiver DC bias before comparing bursts and silence.
    powers = np.mean(np.abs(x - np.mean(x, axis=1, keepdims=True)) ** 2, axis=1)
    quiet = float(np.percentile(powers, 15))
    active = float(np.percentile(powers, 85))
    eps = 1e-20
    contrast_db = 10 * np.log10(max(active, eps) / max(quiet, eps))
    snr_db = (float(10 * np.log10((active - quiet) / quiet))
              if quiet > eps and active > quiet and contrast_db >= 3.0 else None)
    return {"noise_dbfs": float(10 * np.log10(max(quiet, eps))),
            "burst_dbfs": float(10 * np.log10(max(active, eps))),
            "burst_contrast_db": float(contrast_db), "snr_estimate_db": snr_db}


def spectrum(iq, sample_rate, center_hz, fft_size=4096):
    """Average windowed FFT power; bins are relative dBFS, not calibrated dBm."""
    if len(iq) < fft_size:
        raise ValueError("Too few samples for FFT")
    # Limit work while sampling across the entire capture.
    starts = np.linspace(0, len(iq) - fft_size,
                         min(256, max(1, len(iq) // fft_size)), dtype=np.int64)
    taper = np.hanning(fft_size).astype(np.float32)
    total = np.zeros(fft_size, dtype=np.float64)
    for start in starts:
        transform = np.fft.fft(iq[start:start + fft_size] * taper)
        total += np.abs(transform) ** 2
    total /= len(starts) * (np.sum(taper) ** 2)
    freqs = np.fft.fftshift(np.fft.fftfreq(fft_size, d=1.0 / sample_rate)) + center_hz
    return freqs, 10 * np.log10(np.maximum(np.fft.fftshift(total), 1e-20))


def experiment_fields():
    base = [
        "run_id", "window_start_utc", "window_end_utc", "window_seconds",
        "waveform_type", "modulation", "monitor_device", "tx_device", "rx_device",
        "tx_antenna", "rx_antenna",
        "frequency_hz", "tx_gain_db", "rx_gain_db", "sample_rate_sps",
        "applied_tx_rate_sps", "applied_rx_rate_sps",
        "applied_tx_frequency_hz", "applied_rx_frequency_hz", "duration_minutes",
        "iq_file", "iq_start_sample", "iq_sample_count", "snr_estimate_db",
        "burst_dbfs", "noise_dbfs", "burst_contrast_db", "dc_bin_dbfs",
        "peak_outside_dc_dbfs", "spectrum_first_band_center_hz",
        "spectrum_band_spacing_hz",
    ]
    return base + [f"spectrum_band_{i:02d}_dbfs" for i in range(SPECTRUM_BANDS)]


def append_window(writer, csv_file, run_id, start_utc, tx_device, rx_device,
                  settings, iq_path, index, iq, sample_rate):
    """One CSV row contains settings, SNR estimate, and an entire 64-band spectrum."""
    metrics = measure(iq, sample_rate)
    freq, power_dbfs = spectrum(iq, sample_rate, settings["applied_rx_frequency_hz"])
    spectrum_linear = 10.0 ** (power_dbfs / 10.0)
    bands = 10.0 * np.log10(np.maximum(
        spectrum_linear.reshape(SPECTRUM_BANDS, -1).mean(axis=1), 1e-20))
    center = settings["applied_rx_frequency_hz"]
    outside_dc = np.abs(freq - center) > 5000
    window_start = start_utc + timedelta(seconds=index)
    row = {
        "run_id": run_id,
        "window_start_utc": window_start.isoformat(),
        "window_end_utc": (window_start + timedelta(seconds=len(iq) / sample_rate)).isoformat(),
        "window_seconds": len(iq) / sample_rate,
        "waveform_type": "Burst PSK",
        "modulation": settings["modulation"],
        "monitor_device": settings.get("monitor_device", ""),
        "tx_device": tx_device["args"], "rx_device": rx_device["args"],
        "tx_antenna": settings["tx_antenna"],
        "rx_antenna": settings["rx_antenna"],
        "frequency_hz": settings["frequency_hz"],
        "tx_gain_db": settings["tx_gain_db"], "rx_gain_db": RX_GAIN_DB,
        "sample_rate_sps": settings["sample_rate_sps"],
        "applied_tx_rate_sps": settings["applied_tx_rate_sps"],
        "applied_rx_rate_sps": settings["applied_rx_rate_sps"],
        "applied_tx_frequency_hz": settings["applied_tx_frequency_hz"],
        "applied_rx_frequency_hz": center,
        "duration_minutes": settings["duration_minutes"],
        "iq_file": str(iq_path), "iq_start_sample": index * int(round(sample_rate * WINDOW_SECONDS)),
        "iq_sample_count": len(iq),
        "dc_bin_dbfs": float(power_dbfs[len(power_dbfs) // 2]),
        "peak_outside_dc_dbfs": float(np.max(power_dbfs[outside_dc])),
        "spectrum_first_band_center_hz": center - sample_rate / 2 + sample_rate / (2 * SPECTRUM_BANDS),
        "spectrum_band_spacing_hz": sample_rate / SPECTRUM_BANDS,
        **metrics,
    }
    row.update({f"spectrum_band_{i:02d}_dbfs": float(value)
                for i, value in enumerate(bands)})
    writer.writerow(row)
    csv_file.flush()  # CSV is usable while the collection is still running.
    print(f"Window {index + 1}: SNR={metrics['snr_estimate_db']} dB, "
          f"burst={metrics['burst_dbfs']:.1f} dBFS", flush=True)


def capture_continuously(tx_device, rx_device, settings, output_root):
    try:
        from gnuradio import blocks, gr, uhd
    except ImportError as exc:
        raise RuntimeError("GNU Radio with UHD is required on the radio host") from exc

    rate = settings["sample_rate_sps"]
    center = settings["frequency_hz"]
    tx = gr.top_block("StormWave TX")
    rx = gr.top_block("StormWave RX")
    source = blocks.vector_source_c(tx_burst(settings["modulation"], rate).tolist(), True)
    sink = uhd.usrp_sink(tx_device["args"], uhd.stream_args(cpu_format="fc32", channels=[0]))
    receive = uhd.usrp_source(rx_device["args"], uhd.stream_args(cpu_format="fc32", channels=[0]))
    sink.set_samp_rate(rate)
    sink.set_center_freq(center, 0)
    sink.set_gain(settings["tx_gain_db"], 0)
    receive.set_samp_rate(rate)
    receive.set_center_freq(center, 0)
    receive.set_gain(RX_GAIN_DB, 0)
    sink.set_antenna(settings["tx_antenna"], 0)
    receive.set_antenna(settings["rx_antenna"], 0)
    print(f"TX frontend: {sink.get_subdev_spec(0)}; antenna: {sink.get_antenna(0)}")
    print(f"RX frontend: {receive.get_subdev_spec(0)}; antenna: {receive.get_antenna(0)}")
    settings["applied_tx_rate_sps"] = float(sink.get_samp_rate())
    settings["applied_rx_rate_sps"] = float(receive.get_samp_rate())
    settings["applied_tx_frequency_hz"] = float(sink.get_center_freq(0))
    settings["applied_rx_frequency_hz"] = float(receive.get_center_freq(0))
    applied_rate = settings["applied_rx_rate_sps"]
    if abs(applied_rate - rate) / rate > 0.01:
        raise RuntimeError("RX rate differs from requested rate by more than 1%")
    if abs(settings["applied_tx_rate_sps"] - applied_rate) / rate > 0.01:
        raise RuntimeError("TX and RX applied rates differ by more than 1%")

    run_id = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%S_%fZ")
    iq_path = output_root / f"{run_id}_{settings['modulation']}_rx_iq.cf32"
    csv_path = output_root / "experiment_data.csv"
    fields = experiment_fields()
    if csv_path.exists() and csv_path.stat().st_size:
        with csv_path.open("r", newline="") as existing:
            if next(csv.reader(existing), None) != fields:
                raise RuntimeError(f"Existing CSV has another format: {csv_path}")

    rx_file_sink = blocks.file_sink(gr.sizeof_gr_complex, str(iq_path), False)
    tx.connect(source, sink)
    rx.connect(receive, rx_file_sink)
    sample_block = int(round(applied_rate * WINDOW_SECONDS))
    windows_written = 0
    rx_started = tx_started = False
    rx_start_utc = None
    with csv_path.open("a", newline="") as csv_file:
        writer = csv.DictWriter(csv_file, fieldnames=fields)
        if csv_file.tell() == 0:
            writer.writeheader()
            csv_file.flush()
        try:
            rx.start()
            rx_started = True
            rx_start_utc = datetime.now(timezone.utc)
            time.sleep(TX_DELAY_SECONDS)
            tx.start()
            tx_started = True
            stop_at = time.monotonic() + settings["duration_minutes"] * 60
            # The file sink continually writes IQ; read only completed 1-second windows.
            with iq_path.open("rb") as iq_reader:
                while time.monotonic() < stop_at:
                    available = os.path.getsize(iq_path) // 8
                    if available >= (windows_written + 1) * sample_block:
                        iq = np.fromfile(iq_reader, dtype="<c8", count=sample_block)
                        if len(iq) == sample_block:
                            append_window(writer, csv_file, run_id, rx_start_utc,
                                          tx_device, rx_device, settings, iq_path,
                                          windows_written, iq, applied_rate)
                            windows_written += 1
                    else:
                        time.sleep(min(0.05, max(0.0, stop_at - time.monotonic())))
        finally:
            if tx_started:
                tx.stop()
                tx.wait()
            if rx_started:
                rx.stop()
                rx.wait()
        # Stopping the flowgraph flushes the IQ file. Process remaining data.
        with iq_path.open("rb") as iq_reader:
            iq_reader.seek(windows_written * sample_block * 8)
            remaining = os.path.getsize(iq_path) // 8 - windows_written * sample_block
            while remaining >= sample_block:
                iq = np.fromfile(iq_reader, dtype="<c8", count=sample_block)
                append_window(writer, csv_file, run_id, rx_start_utc,
                              tx_device, rx_device, settings, iq_path,
                              windows_written, iq, applied_rate)
                windows_written += 1
                remaining -= sample_block
            # Include the last fractional second if long enough for the SNR estimator.
            if remaining >= int(applied_rate * 0.3):
                iq = np.fromfile(iq_reader, dtype="<c8", count=remaining)
                append_window(writer, csv_file, run_id, rx_start_utc,
                              tx_device, rx_device, settings, iq_path,
                              windows_written, iq, applied_rate)
                windows_written += 1
    if not windows_written:
        raise RuntimeError("Receiver produced no complete measurement window; check IQ file and radio link")
    return iq_path, csv_path, windows_written


def main():
    print("StormWave two-radio experiment: BPSK/QPSK with periodic quiet intervals")
    devices = discover_devices()
    if len(devices) < 2:
        raise RuntimeError("Two distinct N210/B210 radios must be discoverable by UHD")
    describe = lambda d: f"{d['type']} {d['args']} {d['name']}"
    monitor_device = ""
    available = devices
    if len(devices) >= 3 and input("Reserve one radio for the StormWave GUI monitor? [y/N]: ").strip().lower() == "y":
        monitor = choose("Choose the GUI MONITOR radio (it will be excluded from TX/RX)",
                         devices, describe)
        monitor_device = monitor["args"]
        available = [d for d in devices if d["args"] != monitor_device]
        print(f"Reserved {monitor_device} for the GUI monitor; choose the same radio in StormWave.")
    tx = choose("Choose TRANSMITTER", available, describe)
    rx = choose("Choose RECEIVER", [d for d in available if d["args"] != tx["args"]], describe)
    rx_antenna = choose("Receiver RF input: select the port physically connected to the RX antenna or attenuated cable",
                        ("RX2", "TX/RX"))
    output_root = Path(input("Output folder [./stormwave_experiments]: ").strip()
                       or "./stormwave_experiments").expanduser().resolve()
    output_root.mkdir(parents=True, exist_ok=True)
    while True:
        modulation = choose("Modulation", MODULATIONS)
        frequency = choose("Frequency (GHz)", FREQUENCIES_GHZ)
        gain = choose("TX gain (dB)", TX_GAINS_DB)
        rate = choose("Sample rate (MS/s)", SAMPLE_RATES_MSPS)
        while True:
            try:
                duration_minutes = float(input("Collection duration in minutes (e.g. 1, 2.5): ").strip())
                if math.isfinite(duration_minutes) and duration_minutes >= 0.01:
                    break
            except ValueError:
                pass
            print("Enter a positive duration of at least 0.01 minutes.")
        settings = {"modulation": modulation, "frequency_hz": frequency * 1e9,
                    "tx_gain_db": gain, "sample_rate_sps": rate * 1e6,
                    "duration_minutes": duration_minutes,
                    "monitor_device": monitor_device,
                    "tx_antenna": "TX/RX", "rx_antenna": rx_antenna}
        estimate_mb = rate * 1e6 * 8 * duration_minutes * 60 / 1e6
        print(f"\nApproximate raw IQ disk use: {estimate_mb:.0f} MB "
              f"for {duration_minutes:g} minutes at {rate:g} MS/s.")
        print("Check available storage, permitted RF frequency, antenna/cable connections, "
              "and TX/RX selection.")
        if input("Start this RF transmission? [y/N]: ").strip().lower() != "y":
            print("Experiment cancelled.")
            break
        iq_path, csv_path, window_count = capture_continuously(tx, rx, settings, output_root)
        print(f"Collected {window_count} measurement windows. One CSV: {csv_path}")
        print(f"Raw IQ: {iq_path}")
        if input("Run another configuration? [y/N]: ").strip().lower() != "y":
            break


if __name__ == "__main__":
    try:
        main()
    except (KeyboardInterrupt, EOFError):
        print("\nExperiment stopped.")
    except (RuntimeError, ValueError, OSError) as error:
        raise SystemExit(f"Experiment failed: {error}") from error
```
