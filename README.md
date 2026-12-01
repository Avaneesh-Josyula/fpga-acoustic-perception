# FPGA-Based Acoustic Perception System

Real-time **sound classification, musical note detection and sound direction finding** on a
Spartan-7 FPGA (RealDigital Boolean Board, xc7s50). Two INMP441 I2S microphones feed **one shared
4096-point FFT**, and everything runs in fixed-point hardware without a neural network. Each part
was first written as a Python golden model and then checked bit for bit against the hardware.

**Results from live tests on the board:** claps recognised 96.5% of the time, water 87.5%, paper
84.0%, silence 97.8%, and other sounds rejected as unknown 82.5%. Notes are detected correctly from
A2 to C6, and 18 of 20 clap direction readings were valid.

*Team 12 project for EE2000 Signal Processing at IIT Hyderabad (2026), four members.*

## My contribution (member A in the report)

- **Sound recognition (P2):** designed the 35-value feature vector and the class detector in Python,
  then, together with member D, the fixed-point model and the classifier core that runs on the FPGA
  (`code/5_sound_recognition/`).
- **Board bring-up and integration:** the microphone reader, UART audio streaming to the PC, and
  merging the classifier with the note and direction designs on the shared FFT
  (`code/5_sound_recognition/fpga/`).

Teammates did the direction finding (P4), the FFT and note detection (P1) and the desktop dashboard.
The full split is in Table 22 of the report.

## Repository layout

```
fpr-12.pdf                    final report (new text in blue; mid-term text in black)
ai_log_brief.pdf              AI usage brief
code/
  1_note_detection_python/    (mid-term) golden note detector: own FFT, octave check, interpolation
  2_verilog_fft_sim/          (mid-term) window + FFT IP + peak search, Vivado simulation vs golden model
  3_direction_gcc_phat/       (mid-term) offline GCC-PHAT on two-phone clap recordings
  4_midterm_checks/           (mid-term) scripts behind the mid-term figures/tables
  5_sound_recognition/        sound recognition, from Python to the FPGA, and the FINAL MERGED DESIGN
```

## What is in `code/5_sound_recognition/`

| Path | What |
|---|---|
| `feature_vector.py`, `wav_pipeline.py` | 35-value feature vector, dataset windows (mid-term) |
| `sound_monitor.py` | train / file / live recogniser; **new**: clap hold + 2-of-3 vote (`--clap-hold`, `--vote`) |
| `fpga_audio.py` | records board audio over UART (`level`, `record`, `record-class`, `live`) |
| `fpga_hw_model.py` | **fixed-point model of the FPGA classifier** = training code + golden model; exports `model_params.vh` |
| `fpga_classifier_monitor.py` | PC viewer for the board's UART (`CLS`, `DIR`, note lines; `--check-model`) |
| `fpga_dashboard.py` | desktop dashboard (Tkinter): class, note, direction dial, distances vs thresholds, tables; logs to `dashboard_logs/`, `--replay`, `--demo` |
| `board_tests/` | logs of the final live tests (`cls_<test>.csv` decisions, `uart_<test>.txt` all UART lines) |
| `data/` | laptop-mic recordings (mid-term) |
| `data_board/`, `test_board/` | **board-mic recordings** used for the final model (train / held-out) |
| `model_fpga.npz` | trained fixed-point model (tau scale 2.0, water 1.5, gate 0.012) |
| `fpga/rtl`, `fpga/tb`, `fpga/constraints`, `fpga/scripts`, `fpga/build` | board bring-up: `mic_level_top` (mic alive, LED level), `audio_stream_top` (raw audio to PC at 2 Mbaud, simulated PASS), bitstreams |
| `fpga/classifier/` | **standalone on-FPGA classifier** (own framer + FFT + `sc_core`), Vivado scripts, testbench, bitstream |
| `fpga/merged/` | **final design**: the note/direction design (`fft-note-sim-direction-v2`) + the classifier on the shared FFT. `MERGED_README.md` lists every change made for the merge; `README.md` documents the note and direction parts |


## Running the final design

```bash
cd code/5_sound_recognition/fpga/merged
vivado -mode batch -source scripts/create_merged_project.tcl   # once
vivado -mode batch -source scripts/build_merged.tcl            # bitstream -> build/mic_fft_board_top.bit
```
Program with Vivado Hardware Manager, then on the PC (`pip install numpy scipy pyserial`):
```bash
cd code/5_sound_recognition
python fpga_classifier_monitor.py            # classes + direction + note changes
python fpga_dashboard.py                     # or: the same in a dashboard window
```
Board: display 0 = note, display 1 = sound class (`CLAP H2O PAPr UnKn ----`); SW0 mic select,
SW3:1 gain (notes/direction), SW5:4 octave-check strength, SW6 direction mode.

Retrain the classifier (writes the model into both FPGA designs, then rebuild):
```bash
python fpga_hw_model.py train data_board/ --tau-scale 2.0 --tau-scale-water-flow 1.5 --gate 0.012
python fpga_hw_model.py eval test_board/
```

## Status (15.11.2026)

- P1 note detection (with the octave-error check) and P4 direction finding (evaluated over ±60°) run on the board, bit-exact with their Python models.
- P2: the classifier runs on the board on the shared FFT (100 MHz mic reader, same as the training
  recordings). Final live test (`board_tests/`): clap 96.5%, water 87.5%, paper 84.0% of the non-silent
  decisions correct, silence 97.8%, other sounds rejected as `UnKn` 82.5%. Water is shown for only about
  2-3 s of a 5 s pour (the quieter parts fall below the 0.012 silence gate although they match the water
  class), and short paper bursts are sometimes called water.
- P1 notes: tested live with a phone speaker (B4-C6 with all switches 0; lower notes with gain 4x and
  octave check R=100): correct from A2 to C6 except E3;
  below A2 the board often shows a harmonic (the phone speaker barely produces the low fundamentals). P4 direction: fairly accurate in use (18 of 20 clap readings valid).
- P3 (learning a new sound on the board) was dropped from the scope.
- Not simulated end-to-end after the merge (the FFT IP simulation model was too slow); the classifier's
  arithmetic was checked on the board against the Python model (`--check-model`: no differences).

Vivado project folders and the Python virtual environment are not included; the scripts regenerate them.
