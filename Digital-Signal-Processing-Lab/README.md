# Digital-Signal-Processing-Lab

Lab materials and projects for the Digital Signal Processing Lab course at Sharif University of Technology, instructed by Professor Dr. Massoud Babaie-Zadeh. The work covers real-time audio processing on a TI DSK6416 board (Code Composer Studio projects) and MATLAB-based experiments, including FM radio demodulation with RTL-SDR.

### Labs

**[Lab2](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab2)** — Interrupt-driven real-time audio  
Basic setup on the DSK6416: microphone input at 8 kHz, interrupt service routine that applies a simple volume gain, and output to headphones. Report covers the interrupt configuration and mono-to-stereo handling.

**[Lab3](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab3)** — Continuation of real-time audio processing  
Similar CCS project structure to Lab2 (audio I/O and gain).

**[Lab4](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab4)** — Beat detection  
Energy-based beat detection on the DSK6416: the input buffer is divided into chunks, average energy of each chunk is compared to a moving baseline (sensitivity constant), and LEDs indicate detected beats. Also includes a MATLAB script that generates a synthetic heartbeat-like signal (base tone + periodic high-frequency bursts).

**[lab5](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/lab5)** — DTMF signal generation  
MATLAB generation of Dual-Tone Multi-Frequency (DTMF) signals (standard tone pairs for keypad digits), saved as `.wav` and `.dat`, with time-domain and spectrogram plots. Related CCS project files are also present.

**[Lab6](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab6)** — DTMF tone detection  
Real-time DTMF detection on the DSK6416: frames of audio are correlated against the standard row and column frequencies; when both exceed a threshold, the corresponding LEDs are lit.

**[Lab7](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab7)** — FM stereo and RDS demodulation (offline)  
MATLAB processing of a recorded IQ file from an RTL-SDR. Pipeline includes:  
- Phase demodulation of the FM signal,  
- Extraction of the mono (L+R) channel,  
- Pilot-tone recovery and coherent demodulation of the stereo difference (L−R) signal,  
- Reconstruction of left and right channels,  
- Isolation and basic differential decoding of the RDS subcarrier.  
Report and filter coefficient files (`.mat`) are included.

**[Lab8](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab8)** — Real-time FM reception with RTL-SDR  
MATLAB scripts that receive a live FM station (e.g., 93.5 MHz) via RTL-SDR and demodulate it in real time. One version uses MATLAB’s built-in `FMBroadcastDemodulator`; the other implements a custom phase-differentiation demodulator with designed FIR filters and decimation to 48 kHz audio. Spectrum visualization and audio playback are included. Report discusses frame-size / latency trade-offs.

**[Lab9](https://github.com/MohammadParsaTheFirst/Digital-Signal-Processing-Lab/tree/main/Lab9)** — Efficient filtering for real-time FM  
Extension of the real-time FM demodulator that replaces standard filtering/decimation with block-based methods (overlap-save and overlap-add) for the FIR stages, while still performing phase demodulation and audio playback.

---

The early labs are interrupt-driven C projects for the DSK6416 board; the later labs shift to MATLAB and software-defined radio for FM stereo reception and related DSP blocks (filtering, demodulation, decimation). The implementations and reports are student work that illustrate the main concepts of the course.
