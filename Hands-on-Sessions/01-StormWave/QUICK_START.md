# StormWave hands-on: participant checklist

For the full explanation and RF setup, see [README.md](README.md).

1. **Assign three distinct radios:** M = GUI monitor, T = script TX, R = script RX. Write down serials/IPs. For only two radios, stop the GUI monitor and use both for the script.
2. **Check devices and space** in the container: `uhd_find_devices`, `df -h .`. Reserve about **480 MB/min at 1 MS/s** or **960 MB/min at 2 MS/s** for raw IQ. Use permitted RF settings and properly attenuated cable connections.
3. **Show StormWave:** In the graphical desktop run `cd /opt/stormwave && python3 run_gui.py`. Show the Configuration, Waveform Tools, Log, and Data Collection tabs. Leave the GUI waveform stopped.
4. **Choose M:** Click **Reinitialize Monitor USRP**, select M, then click **Monitor OFF**. Change the monitor frequency to `2.465e9`; toggle the monitor **OFF and back ON** to apply the new frequency. Check the displayed monitor serial.
5. **Run the terminal experiment** from the directory containing the `.py` file: `python3 stormwave_rf_experiment.py`. Answer `y` to reserve M and choose the same serial/IP as in the GUI; select T, R, and the physically connected receiver input (`RX2` or `TX/RX`). Use a **new output folder**.
6. **Start a short test:** BPSK, 2.465 GHz, 10 dB TX gain, 1 MS/s, `0.5` minutes. Review printed TX/RX frontend and antenna. Enter `y` to transmit. Watch the GUI monitor and terminal output together.
7. **Inspect files:** Open `experiment_data.csv` in the output folder. `run_id` groups one experiment; `snr_estimate_db` is an estimated on/off power ratio. `spectrum_band_00_dbfs` to `spectrum_band_63_dbfs` are the coarse spectrum. The separate `.cf32` file contains raw RX IQ.
8. **Compare runs:** Enter `y` to run again, changing only **TX gain** to 6.5 or 15 dB. Compare complete middle rows. Empty SNR means burst/quiet separation was below 3 dB; check RF path, selected port, and radio roles.
9. **Finish:** Enter `n`; turn the GUI monitor off. Retain result files in experiment storage, outside Git.

The terminal transmits its own **Burst PSK** waveform. The GUI is used for introduction and third-radio live monitoring; the script's receiver generates the CSV. No BER or decoded packet result is produced.
