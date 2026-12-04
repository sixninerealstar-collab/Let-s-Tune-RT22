# Let's Tune REALTIME  (VST3 / Standalone, for FL Studio and any VST3 host)

Real-time auto-tune plugin written in C++ with the JUCE framework.
The DSP engine (`Source/AutoTuneEngine.h`) has no JUCE dependency and is covered by offline tests.

![preview](Preview/preview.png)
![advanced](Preview/preview_advanced.png)

## How it works

| Stage | What it does |
|---|---|
| **Pitch detection** | YIN algorithm (cumulative-mean-normalised difference) on a decimated copy of the signal, then refined at the full sample-rate with parabolic interpolation (sub-cent accuracy). Octave-error suppression by frame-to-frame continuity. |
| **Scale matching** | Converts the detected pitch to a MIDI note, finds the nearest *allowed* note for the chosen Key + Scale (45 scales), the per-note on/off keyboard, or notes held on the MIDI input. Hysteresis stops it flipping between notes. |
| **Pitch shifting** | Time-domain PSOLA: pitch-synchronous grains, waveform-similarity aligned (fractional mark tracking), Hann windowed overlap-add. Because grains keep their own spectral envelope, formants are preserved. |
| **Retune speed** | Smoothing time of the correction. 0 ms = instant "T-Pain / robotic" snap, 100-400 ms = gentle, natural. |

## Controls (Antares-style feature set)

* **Input Type** - Soprano / Alto-Tenor / Low Male / Instrument / Bass Instrument (tracking range; sets latency)
* **Key + Scale** - 45 scales in all 12 keys: Chromatic, Major, Minor, Harmonic/Jazz Melodic Minor, the modes, pentatonics, Blues, Whole Tone, Diminished, Harmonic Major, Phrygian Dominant, Double Harmonic, Hungarian, Neapolitan, Persian, Altered, Bebop, Hirajoshi, In Sen, Iwato, Yo, Kumoi, Egyptian, Pelog ...
* **Note keyboard** - 4 octaves, three-state keys (On / Bypass / Remove)
* **Retune Speed** 0-400 ms
* **Humanize** - sustained notes retune more slowly (keeps natural movement)
* **Flex-Tune** - small natural pitch deviations around the target are left alone
* **Natural Vibrato** -100..+100 - 0: vibrato follows Retune Speed, + brings the sung vibrato back (+50) or exaggerates it (+100), - reduces it even with slow retune. Also works on Bypass notes
* **Tracking** - pitch-tracker sensitivity
* **Classic mode** (Advanced) - switches off Flex-Tune, Throat Length and Transpose
* **Formant Shift / Keep Formants** - throat-length style formant control; off = chipmunk / deep voice effect
* **Transpose** +-12 st, **Detune** +-100 ct, **Reference A** 415-466 Hz
* **Create Vibrato** - shape, rate, pitch amount, onset delay / onset rate (ms), variation, plus Amplitude and Formant amount locked to the vibrato (Advanced panel)
* **Targeting Ignores Vibrato** - note choice from the vibrato-free centre pitch
* **MIDI Target Notes** - play notes on a MIDI track and the voice is pulled to them (no notes held = pass-through). Advanced panel: **Learn Scale** (clears the scale, played notes switch on), **All Octaves**, **Hold**
* **Mix**, **Output gain**, **Bypass**, live **pitch graph**, note + cents readout

Not included (compared with the commercial plugin): graphical note editing ("Graph mode"), Auto-Key detection, Classic-mode algorithm, ARA support.

## Scale editor and Advanced panel

Every MIDI note has three states: **On** (target), **Bypass** (orange - a pitch near it passes uncorrected) and **Remove** (grey - dropped, the voice goes to the next nearest note).
* Click a key on the keyboard: edits that note in one octave. **EDIT: REMOVE / BYPASS** chooses what a click does.
* **ADVANCED** opens the scale rows (Cents / Bypass / Remove) - edits there apply to every octave.
* **Set Major / Set Minor** drop every note outside the major / natural-minor scale of the key, **Set All** restores the Key + Scale preset, **Bypass All / Remove All** set everything.
* Example: choose *Minor*, then Remove two notes (the 2nd and the b6) = minor pentatonic. Changing Key or Scale resets the edits.
* **LATCH** keeps keyboard-edit mode on; the edits are saved with the project.

## Build

Requirements: CMake 3.22+, a C++17 compiler (Visual Studio 2022 "Desktop development with C++"), Git, internet on first configure (JUCE 8.0.4 is downloaded).

```
cmake -B build -A x64
cmake --build build --config Release
```
Add `-DATN_COPY_AFTER_BUILD=ON` to copy the `.vst3` straight into `C:\Program Files\Common Files\VST3` (run as Administrator).

### Automatic build on GitHub (exe installer + VST3)
1. Create a GitHub repository and push this folder.
2. **Actions > Build** runs on every push: DSP tests on Linux, then Windows build + Inno Setup installer. Download them from the run's *Artifacts* (`LetsTuneRealtime-Setup-x.y.z.exe`, `LetsTuneRealtime-VST3-x.y.z.zip`).
3. Push a tag like `v1.0.0` (`git tag v1.0.0 && git push --tags`) to publish them as a GitHub Release.

Run the installer (installs the VST3 to `C:\Program Files\Common Files\VST3`), then in **FL Studio**: Options > Manage plugins > *Find plugins*; load "Let's Tune REALTIME" as an effect on the mixer insert carrying the vocal.
Latency (about 40 ms with the default input type) is reported to the host, so FL compensates automatically.

MIDI target mode: set the plugin wrapper's MIDI input port in FL Studio and send notes from a Piano roll channel to that port.

## Test the DSP without a DAW

```
python3 Tools/test_engine.py        # needs numpy and g++
```
30 automated checks: snapping accuracy (< 0.2 cent), scale handling, removed notes, retune speed, vibrato flatten/keep, flex-tune, formant preservation, MIDI target, unvoiced pass-through, bypass, stability.

## Files

```
CMakeLists.txt
Source/AutoTuneEngine.h    DSP (YIN + scale logic + PSOLA + vibrato)
Source/PluginProcessor.*   parameters, MIDI, host glue
Source/PluginEditor.*      UI (pitch graph, keyboard, knobs)
Tools/                     offline test tool + scale reference
installer/                 Inno Setup script (exe installer)
.github/workflows/         CI: tests, Windows build, installer, release
LICENSE.md                 licence note (AGPL-3.0)
Preview/                   UI preview (html + png)
```
