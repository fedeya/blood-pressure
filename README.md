# Blood Pressure

A heart monitor for your terminal. Watch your Mac or a single process. CPU load drives the heartbeat. When the process exits, the monitor flatlines.

![Blood Pressure tracks a real process from rest through a CPU spike to its final heartbeat](docs/monitor.gif)

Written in [Blood](https://github.com/anomalyco/blood) for Apple Silicon. The clinical readings are fictional. The CPU time, memory use and process exits are real.

[Watch with sound](docs/monitor.mp4) · 12 seconds. The video captures the monitor's pixel buffer and replays its audio events through the Blood synthesizer.

## First run

Use macOS 15 or later on Apple Silicon with the Xcode Command Line Tools. Install those with `xcode-select --install` if needed. Both packages pin Blood 0.0.19. If you already have Blood, skip the compiler installation.

```sh
curl -fL https://raw.githubusercontent.com/anomalyco/blood/v0.0.19/tools/install/install.sh -o /tmp/blood-install.sh
sh /tmp/blood-install.sh --version 0.0.19
export PATH="$HOME/.blood/bin:$PATH"
```

Clone the repository, fetch the locked Blood packages and build both executables.

```sh
git clone https://github.com/fedeya/blood-pressure.git
cd blood-pressure
blood pkg fetch
blood build --release -o blood-pressure
(cd workload && blood build --release -o ../patient)
./blood-pressure
```

The binaries run without a compiler, audio player or other third-party runtime. To use the command from anywhere, copy `blood-pressure` into a directory on your PATH.

## On call

| Command | Patient |
| --- | --- |
| `./blood-pressure` | The whole Mac |
| `./blood-pressure --pid 1234` | One process, pinned to its PID and start time |
| `./blood-pressure --name "opencode"` | An exact, unique macOS process name |
| `./blood-pressure --mute` | The Mac with audio disabled. Combine with any target. |

**M** toggles audio. **Q** or **Ctrl+C** leaves the monitor.

For a recording, try a 120 × 35 Ghostty window with normal line spacing. Follow the workload walkthrough below. The monitor stays open after the process exits and the flatline tone continues until muted or closed.

Ghostty and Kitty automatically use pixel graphics. Blood draws the trace and type with macOS Core Graphics and Core Text, then sends only changed tiles through the Kitty graphics protocol. Keep image support enabled in the terminal. The minimum display is 64 × 22.

Inside tmux, screen and other terminals, the monitor uses Unicode octants or Braille. Set `BLOOD_PRESSURE_GRAPHICS=0` to force text or `BLOOD_PRESSURE_GRAPHICS=1` to opt into pixels on another compatible terminal. If glyphs are missing, try `BLOOD_TERM_GLYPHS=block ./blood-pressure` for Braille.

## Pull the plug

1. In one terminal, run `./patient`. It prints its PID and repeats a 16-second exercise cycle. The load climbs gradually, with a second worker joining from 5.5 to 9 seconds. The peak target is 136% CPU across two cores. Both workers then ease off and rest. The workload uses fixed working memory and makes no network requests.
2. In a second terminal, run `./blood-pressure --name patient` or use the printed PID.
3. When the trace turns red, press **Ctrl+C in the workload terminal**. Leave the monitor alone.

The monitor never signals the patient. It watches for an exit through Darwin kqueue and checks the process identity at each sample. A replacement process cannot inherit the chart. Only a kernel-reported exit status can add a signal to the death record. The local timestamp records when the monitor detected the exit. An unreadable live process produces a telemetry warning and retains its last readings. An inaccessible initial target is refused. If audio output cannot start, the screen shows NO AUDIO.

## Inside the monitor

| Reading | Input |
| --- | --- |
| HR | Host busy ticks or process user + system time. A process using two full cores reads 200% CPU. The displayed CPU percentage stays uncapped, while the simulated heart rate levels off near 196. |
| NIBP | Estimated host RAM use, including internal, wired and compressed pages and discounting purgeable pages. The footer also shows process RSS when attached. |
| RR | One-minute load per logical CPU or patient thread count, plus exertion. |
| SpO2 | Remaining CPU and memory headroom. |

The ECG uses continuous P, Q, R, S and T pulses with rate-dependent timing, slight interval variation and baseline wander. A 240 Hz simulation fills a six-second ring. The pixel renderer layers a bright core over two wider, translucent strokes. The text renderer bins the signal into stationary subcolumns to preserve narrow peaks. Both send terminal updates at up to 60 FPS. Telemetry runs on separate deadlines of 125 ms for a process and 350 ms for the host.

The same R event drives the trace and a Blood oscillator. AudioToolbox consumes three 5 ms mono buffers at 48 kHz. Actual audible latency depends on the output device. Wired headphones or the built-in speakers work best for recording.

The [Blood repository](https://github.com/anomalyco/blood) supplies the terminal host and diff encoder, motion easing and DSP. The Darwin sampler follows its [bpm process monitor](https://github.com/anomalyco/blood/tree/v0.0.19/apps/bpm/procs). The app uses the terminal grid directly for full control over subcell strokes. Upstream notices are in [notices/blood](notices/blood/).

## Verification

```sh
blood check
blood lint *.blood
blood test
blood test --release --asan
(cd workload && blood check && blood lint && blood test)
```

The tests cover the waveform, load transitions, multicore accounting, identity changes, exit status, native counters, screen resizing, diff output, the death record, and audio timing and envelopes. The native audio test opens the default output and queues silence. It requires an available output device.

[MIT license](LICENSE)
